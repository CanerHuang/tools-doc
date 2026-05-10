以下是 DPDK 三個典型範例整理：

| 範例                                       | 核心概念                        | 適合情境        | 主要優點       | 主要缺點          |
| ---------------------------------------- | --------------------------- | ----------- | ---------- | ------------- |
| **輪詢模式驅動程式 PMD**                         | CPU 不等中斷，持續 poll RX queue   | 高吞吐、低延遲封包處理 | 效能最好、延遲穩定  | CPU 長時間忙等、耗電高 |
| **中斷模式 Interrupt**                       | 沒封包時睡眠，有封包靠 RX interrupt 喚醒 | 流量低或間歇性流量   | 省電、CPU 可休息 | 喚醒延遲較高，尖峰效能較差 |
| **負載感知混合模式 Load-based Power Management** | 高負載用 poll，低負載降頻或睡眠          | 想兼顧效能與省電    | 效能/功耗折衷最佳  | 邏輯較複雜，需要調參    |

## 1. 輪詢模式驅動程式 PMD

DPDK 的 PMD 直接存取 RX/TX descriptor，不靠封包中斷來收送封包，因此可以減少 interrupt overhead，提升封包處理速度。官方文件也說明 PMD 主要流程是：poll RX queue、處理封包、再送到 TX queue。([DPDK 文檔][1])

簡化流程：

```c
while (1) {
    nb_rx = rte_eth_rx_burst(port_id, queue_id, pkts, MAX_PKT_BURST);

    for (i = 0; i < nb_rx; i++) {
        process_packet(pkts[i]);
    }

    rte_eth_tx_burst(port_id, queue_id, pkts, nb_rx);
}
```

適合用在防火牆、路由器、L3 forwarding、IDS/IPS、5G UPF 等高 PPS 場景。

## 2. 中斷模式 Interrupt

中斷模式的想法是：平常仍可 poll，但當連續沒有封包時，打開 RX interrupt，讓 core 睡眠；等 NIC 收到封包後觸發 interrupt，再喚醒處理。DPDK `l3fwd-power` 範例中就有 `main_intr_loop()`，會在所有 RX queue 連續空閒時啟用中斷並睡到 RX interrupt 發生。([DPDK][2])

簡化流程：

```c
while (1) {
    nb_rx = rte_eth_rx_burst(port_id, queue_id, pkts, MAX_PKT_BURST);

    if (nb_rx > 0) {
        process_packets(pkts, nb_rx);
    } else {
        enable_rx_interrupt(port_id, queue_id);
        sleep_until_interrupt();
        disable_rx_interrupt(port_id, queue_id);
    }
}
```

適合低流量、控制面、管理介面、或不希望 CPU 一直 100% busy-loop 的場景。

## 3. 負載感知混合模式 Load-based Power Management

這是 `l3fwd-power` 的重點：根據 RX queue 的負載動態調整 CPU P-state/C-state。P-state 控制頻率與電壓；C-state 控制 idle/sleep 深度。官方文件說明此範例會根據最近 poll 到的封包數與 RX descriptor 狀態，產生頻率調整與睡眠時間建議。([DPDK][2])

簡化邏輯：

```c
while (1) {
    nb_rx = rte_eth_rx_burst(port_id, queue_id, pkts, MAX_PKT_BURST);

    if (nb_rx == MAX_PKT_BURST) {
        scale_cpu_frequency_up();
        process_packets(pkts, nb_rx);
    } else if (nb_rx == 0) {
        idle_count++;

        if (idle_count < threshold)
            rte_pause();
        else
            enter_sleep_or_interrupt_mode();
    } else {
        process_packets(pkts, nb_rx);
    }
}
```

官方範例中，若 RX descriptor 超過特定門檻會提高頻率；若長時間沒有封包，則會進入短暫 sleep，甚至讓 CPU 進入較深 C-state。([DPDK][2])

**一句話比較：**

PMD 是「效能優先」，Interrupt 是「省電優先」，Load-based Power Management 是「根據流量在效能與省電之間切換」。

[1]: https://dpdk.readthedocs.io/en/v1.8.0/prog_guide/poll_mode_drv.html "8. Poll Mode Driver — DPDK  documentation"
[2]: https://doc.dpdk.org/guides/sample_app_ug/l3_forward_power_man.html "22. L3 Forwarding with Power Management Sample Application — Data Plane Development Kit 26.03.0 documentation"
