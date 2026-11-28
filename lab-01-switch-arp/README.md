# Lab 1: Switch MAC Tablosu ve ARP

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


### ARP isteği ve cevabı
ARP'ın nasıl çalıştığını görmek için Packet Tracer'ı Simulation moduna aldım, filtrede yalnızca ARP ve ICMP'yi bıraktım ve PC0'dan PC3'e bir ping paketi gönderdim.

**ARP isteği (broadcast):** PC0, PC3'ün MAC adresini bilmediği için "192.168.1.20 kim?" diye herkese soran bir ARP isteği oluşturdu. Ethernet çerçevesinde hedef MAC adresi `FFFF.FFFF.FFFF`, yani broadcast. Switch isteği Fa0/1 portundan aldı, hedef broadcast olduğu için çerçeveyi geldiği port hariç diğer portlara (bu topolojide Fa0/2) yaydı (flooding). İstek PC3'e ulaştı.

| Alan | Değer |
|---|---|
| Kaynak MAC | 0001.638E.DDD9 (PC0) |
| Hedef MAC | FFFF.FFFF.FFFF (broadcast) |
| Kaynak IP | 192.168.1.10 |
| Hedef IP | 192.168.1.20 |

![ARP isteği](arp-istegi.png)

**ARP cevabı (unicast):** PC3 hedef IP'nin kendisi olduğunu görüp cevap verdi. Cevap broadcast değil, doğrudan PC0'a gitti. Switch, PC0'ın MAC adresini istek sırasında Fa0/1 portunda öğrenmişti. Bu yüzden cevabı Fa0/2'den alıp yalnızca Fa0/1'e iletti.

| Alan | Değer |
|---|---|
| Kaynak MAC | 00D0.BC51.3166 (PC3) |
| Hedef MAC | 0001.638E.DDD9 (PC0) |
| Kaynak IP | 192.168.1.20 |
| Hedef IP | 192.168.1.10 |

![ARP cevabı](arp-cevabi.png)

**Fark:** İstek, hedefin yerini bilmediği için broadcast olarak herkese gitti. Cevap ise hedefin MAC adresi bilindiği için tek bir porta iletildi yani unicast olarak geldi. 
