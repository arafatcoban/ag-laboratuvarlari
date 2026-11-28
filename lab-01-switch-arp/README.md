# Lab 1: Switch, ARP ve ICMP

## Amaç
Bu laboratuvarda aynı ağdaki iki bilgisayarın birbirini nasıl bulduğunu ve haberleştiğini Cisco Packet Tracer'da inceledim. Hedefim, bir ping işleminde ARP işlemi ve switch'in MAC adres tablosu oluşturma sisteminin nasıl çalıştığını Simulation modunda paket paket görmekti.

## Topoloji
Topoloji bir switch ve iki bilgisayardan oluşuyor. PC0, switch'in FastEthernet0/1 portuna; PC3 ise FastEthernet0/2 portuna düz (straight-through) bakır kablo ile bağlı. Ağda router yok. İki bilgisayar da aynı ağda olduğu için varsayılan ağ geçidi (default gateway) tanımlanmadı.

![Topoloji](topoloji.png)

## Cihazlar ve IP adresleri
| Cihaz | Switch portu | IP adresi | Alt ağ maskesi |
|---|---|---|---|
| Switch0 (2960-24TT) | - | - | - |
| PC0 | Fa0/1 | 192.168.1.10 | 255.255.255.0 |
| PC3 | Fa0/2 | 192.168.1.20 | 255.255.255.0 |

IP adresleri DHCP ile değil, elle (statik) verildi.
