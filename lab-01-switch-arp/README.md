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


## Adımlar ve gözlemler

### ARP tablosu
PC0'dan PC3'e ping atmadan önce PC0'ın komut satırında `arp -a` ile tablonun boş olduğunu kontrol ettim.

Daha sonra PC0'dan PC3'e (`ping 192.168.1.20`) ping attım. PC0, PC3'ün MAC adresini bilmediği için paketi göndermeden önce ARP ile bu adresi öğrenmek zorunda kaldı. Ping'den sonra `arp -a` komutunu tekrar çalıştırdığımda tabloda PC3'ün IP adresi ile MAC adresinin eşleştiğini gördüm.

| IP adresi | MAC adresi | Tür |
|---|---|---|
| 192.168.1.20 | 00D0.BC51.3166 | Dinamik |

Bu kayıt dinamik, yani PC0 kendisi öğrendi, elle girilmedi.

![ARP tablosu](arp-tablosu.png)

### Switch MAC tablosu
Ping'den önce switch'in CLI'ında `clear mac address-table dynamic` komutuyla otomatik öğrenilmiş MAC kayıtlarını sildim. Ardından PC0'dan PC3'e ping atıp `show mac address-table` komutunu çalıştırdım.

Switch, bir çerçeve (frame) geldiğinde çerçevenin **kaynak MAC adresini** ve geldiği portu tabloya kaydediyor. Bu sayede ping trafiğinden sonra iki bilgisayarın da MAC adresini ve hangi portta olduklarını öğrendi:

| VLAN | MAC adresi | Port | Tür |
|---|---|---|---|
| 1 | 0001.638E.DDD9 | Fa0/1 | Dinamik (PC0) |
| 1 | 00D0.BC51.3166 | Fa0/2 | Dinamik (PC3) |

Kayıtlar dinamik, yani switch kendisi öğrendi. VLAN sütununda 1 yazıyor, çünkü portlara özel bir VLAN atamadım ve tüm portlar varsayılan VLAN 1'de. İlgili .pkt dosyasını indirip adımları yaptığınızda zaten farkediliyor. 
