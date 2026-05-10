下面是一個**最小 DPDK 範例**：把實體 DPDK port 和 `tap0` 互相轉發。

```c
// dpdk_tap_bridge.c
#include <stdint.h>
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>

#include <rte_eal.h>
#include <rte_ethdev.h>
#include <rte_mbuf.h>

#define RX_RING_SIZE 1024
#define TX_RING_SIZE 1024
#define NUM_MBUFS 8191
#define MBUF_CACHE_SIZE 250
#define BURST_SIZE 32

static struct rte_mempool *mbuf_pool;

static void port_init(uint16_t port)
{
    struct rte_eth_conf port_conf = {0};
    const uint16_t rx_rings = 1, tx_rings = 1;

    if (!rte_eth_dev_is_valid_port(port))
        rte_exit(EXIT_FAILURE, "Invalid port %u\n", port);

    if (rte_eth_dev_configure(port, rx_rings, tx_rings, &port_conf) < 0)
        rte_exit(EXIT_FAILURE, "Cannot configure port %u\n", port);

    if (rte_eth_rx_queue_setup(
            port, 0, RX_RING_SIZE,
            rte_eth_dev_socket_id(port),
            NULL, mbuf_pool) < 0)
        rte_exit(EXIT_FAILURE, "RX queue setup failed on port %u\n", port);

    if (rte_eth_tx_queue_setup(
            port, 0, TX_RING_SIZE,
            rte_eth_dev_socket_id(port),
            NULL) < 0)
        rte_exit(EXIT_FAILURE, "TX queue setup failed on port %u\n", port);

    if (rte_eth_dev_start(port) < 0)
        rte_exit(EXIT_FAILURE, "Cannot start port %u\n", port);

    rte_eth_promiscuous_enable(port);

    printf("Port %u started\n", port);
}

static void forward_burst(uint16_t rx_port, uint16_t tx_port)
{
    struct rte_mbuf *bufs[BURST_SIZE];

    uint16_t nb_rx = rte_eth_rx_burst(rx_port, 0, bufs, BURST_SIZE);
    if (nb_rx == 0)
        return;

    uint16_t nb_tx = rte_eth_tx_burst(tx_port, 0, bufs, nb_rx);

    for (uint16_t i = nb_tx; i < nb_rx; i++)
        rte_pktmbuf_free(bufs[i]);
}

int main(int argc, char **argv)
{
    int ret = rte_eal_init(argc, argv);
    if (ret < 0)
        rte_exit(EXIT_FAILURE, "EAL init failed\n");

    uint16_t nb_ports = rte_eth_dev_count_avail();
    if (nb_ports < 2)
        rte_exit(EXIT_FAILURE,
                 "Need 2 DPDK ports: physical NIC + TAP vdev\n");

    mbuf_pool = rte_pktmbuf_pool_create(
        "MBUF_POOL",
        NUM_MBUFS * nb_ports,
        MBUF_CACHE_SIZE,
        0,
        RTE_MBUF_DEFAULT_BUF_SIZE,
        rte_socket_id());

    if (mbuf_pool == NULL)
        rte_exit(EXIT_FAILURE, "Cannot create mbuf pool\n");

    uint16_t phy_port = 0;
    uint16_t tap_port = 1;

    port_init(phy_port);
    port_init(tap_port);

    printf("Forwarding:\n");
    printf("  DPDK physical port %u <-> TAP port %u\n", phy_port, tap_port);

    while (1) {
        forward_burst(phy_port, tap_port);
        forward_burst(tap_port, phy_port);
    }

    return 0;
}
```

編譯：

```bash
gcc dpdk_tap_bridge.c -o dpdk_tap_bridge $(pkg-config --cflags --libs libdpdk)
```

執行範例：

```bash
sudo ./dpdk_tap_bridge \
  -l 0-1 -n 4 \
  -a 0000:03:00.0 \
  --vdev=net_tap0,iface=tap0
```

Linux 端會看到：

```bash
ip link show tap0
sudo ip link set tap0 up
sudo ip addr add 192.168.100.2/24 dev tap0
```

架構是：

```text
Linux service
    |
  tap0
    |
DPDK TAP PMD
    |
DPDK app forwarding
    |
physical NIC bound to vfio/uio
```

這個範例只是**純 L2 轉發**，沒有 ARP/NAT/firewall。Linux service 要能正常通，對端網路也要知道怎麼回到 `tap0` 的 IP/網段。
