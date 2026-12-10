# Lab 2: Switch'in Temel Yapılandırması ve Erişim Şifreleri

## Amaç
Yeni bir Cisco switch fabrika ayarlarıyla gelir: bir ismi yoktur, hiçbir şifresi yoktur ve console kablosunu takan herkes tüm ayarları değiştirebilir. Bu laboratuvarda Cisco Packet Tracer'da boş bir switch'e isim verdim, switch'e girişin her yolunu şifreyle korudum ve bu şifrelerin ayarlarda nasıl saklandığını inceledim.

## Önce kavramlar
Adımlara geçmeden önce lab boyunca kullandığım kavramları kısaca açıklamak istiyorum:

- **Console bağlantısı:** Switch'e özel bir kabloyla (console kablosu) doğrudan bağlanıp ayar yapmaktır. Switch'in henüz ağ ayarı olmasa bile çalışır. Bu yüzden yeni bir cihaz her zaman ilk olarak console'dan yapılandırılır.
- **Telnet ve VTY hatları:** Telnet, bir cihaza kablo takmadan **ağ üzerinden** uzaktan bağlanmayı sağlayan bir protokoldür. Ağ üzerinden bağlanan kullanıcılar switch'te **VTY (Virtual Terminal)** denen sanal hatları kullanır. Cisco, VTY hatlarına şifre verilmezse telnet bağlantısına hiç izin vermez.
- **IOS modları:** Cisco cihazlarda her komut her yerde yazılamaz. Komut satırı katmanlı bir yapıdadır:

| Görünüm | Mod | Ne yapılır |
|---|---|---|
| `Switch>` | User EXEC | Sadece sınırlı görüntüleme |
| `Switch#` | Privileged EXEC | Tüm `show` komutları, kaydetme |
| `Switch(config)#` | Global Config | Cihazın genel ayarları |
| `Switch(config-line)#` | Line Config | Console ve VTY hatlarının ayarları |

- **running-config ve startup-config:** running-config, cihazın RAM'inde tutulan ve o an çalışan ayarlardır; cihaz kapanırsa silinir. startup-config ise kalıcı bellekte (NVRAM) tutulur ve açılışta yüklenir.

## Topoloji
Topoloji bir switch ve bir bilgisayardan oluşuyor. PC0 ile switch arasında görevleri farklı iki kablo var:

- **Console kablosu (açık mavi):** PC0'ın RS 232 portundan switch'in Console portuna. Bu lab'daki tüm ayarlar bu kablo üzerinden yapıldı.
- **Düz (straight-through) bakır kablo (siyah):** PC0'ın FastEthernet0 portundan switch'in FastEthernet0/1 portuna. Bu kablo normal ağ bağlantısı içindir ve bir sonraki lab'da telnet bağlantısı bu kablo üzerinden yapılacak.

![Topoloji](topoloji.png)

## Cihazlar
| Cihaz | Model | Bağlantı |
|---|---|---|
| SW1 | 2960-24TT | - |
| PC0 | PC | RS 232 → Console, Fa0 → Fa0/1 |

Bu lab'da cihazlara henüz IP adresi verilmedi.

## Adımlar ve gözlemler

### 1. Console ile bağlanma
PC0'da Desktop → Terminal yolunu izleyip varsayılan ayarlarla bağlandım. Enter'a bastıktan sonra `Switch>` satırını görerek switch'e ulaştığımı doğruladım.

### 2. İsim, enable şifresi ve console şifresi
Switch'te önce `enable` ile yetkili moda, `configure terminal` ile ayar moduna geçtim ve şu ayarları yaptım:

```
no ip domain-lookup
hostname SW1
enable secret cisco123
line console 0
 password konsol123
 login
```

- `no ip domain-lookup`: Yanlış yazılan bir komutu switch'in bir alan adı sanıp DNS'te aramasını ve bu sırada donmasını engeller.
- `hostname SW1`: Switch'e isim verir. Komut yazılır yazılmaz komut satırı `SW1(config)#` olarak değişti.
- `enable secret`: Yetkili moda (`#`) geçişi şifreyle korur. `enable password` yerine `secret` kullandım çünkü `secret` şifreyi hash'leyerek saklar.
- `line console 0` → `password` → `login`: Console hattına şifre verir. `login` komutu yazılmazsa şifre tanımlı olsa bile sorulmaz.

![Temel ayar komutları](konsol_enable_sifresi.png)

### 3. Şifreleri test etme
Ayarlardan sonra switch'ten çıkıp tekrar bağlandım. Bu sefer önce console şifresi (`User Access Verification`), ardından `enable` yazdığımda enable şifresi soruldu. Yazılan şifreler ekranda görünmüyor.

![Şifre soran giriş ekranı](enable_konsol_sifre_girme.png)

### 4. VTY (telnet) hatlarına şifre verme
Uzaktan bağlanılabilmesi için VTY hatlarına da şifre verdim:

```
line vty 0 4
 password telnet123
 login
```

`vty 0 4`, 0'dan 4'e kadar olan 5 sanal hattın hepsine aynı ayarı tek seferde uygular. Yani aynı anda 5 kişi telnet ile bağlanabilir.

![VTY şifre komutları](telnet_sifre_verme.png)

### 5. Şifrelerin ayarlarda nasıl göründüğü
`show running-config` ile yaptığım ayarlara baktığımda üç önemli şey fark ettim:

- **Console ve VTY şifreleri düz metin olarak görünüyor** (`password konsol123`, `password telnet123`). Ekrana bakan herkes bu şifreleri okuyabilir. Bu bir güvenlik açığı; bir sonraki lab'da `service password-encryption` ile bunu gidereceğim.
- **`line vty 5 15`** diye ikinci bir VTY grubu var. 2960 switch'te aslında 16 sanal hat (0-15) bulunuyor. Ben yalnızca 0-4'e şifre verdim; 5-15'te şifre olmadığı için bu hatlardan bağlantı kabul edilmiyor.
- **`interface Vlan1` altında `no ip address` ve `shutdown`** yazıyor. Switch'in henüz bir IP adresi yok ve yönetim arayüzü kapalı. Bu yüzden VTY şifresini vermiş olsam da telnet bağlantısını henüz test edemiyorum.

![running-config'de şifreler](sifreleri_gorme.png)

### 6. Ayarları kaydetme
Son olarak `copy running-config startup-config` komutuyla ayarları kalıcı belleğe kaydettim. Bu yapılmazsa switch yeniden başladığında tüm ayarlar silinir.

## Kullanılan komutlar
| Komut | Mod | Ne işe yarar |
|---|---|---|
| `enable` | `>` | Yetkili moda geçer |
| `configure terminal` | `#` | Ayar moduna geçer |
| `no ip domain-lookup` | `(config)#` | Hatalı komutlarda DNS aramasını kapatır |
| `hostname SW1` | `(config)#` | Cihaza isim verir |
| `enable secret <şifre>` | `(config)#` | Yetkili moda geçişi hash'li şifreyle korur |
| `line console 0` | `(config)#` | Console hattının ayarlarına girer |
| `line vty 0 4` | `(config)#` | 0-4 arası sanal hatların ayarlarına girer |
| `password <şifre>` | `(config-line)#` | Hatta şifre tanımlar |
| `login` | `(config-line)#` | Girişte şifre sorulmasını sağlar |
| `show running-config` | `#` | Çalışan ayarları gösterir |
| `copy running-config startup-config` | `#` | Ayarları kalıcı olarak kaydeder |

## Öğrendiklerim
- Yeni bir switch'e ilk erişim console üzerinden yapılır. Switch'e IP verilmeden ağ üzerinden bağlanmak mümkün değil.
- Bir switch'e girişin birden fazla yolu var (console, VTY) ve her birinin ayrı ayrı korunması gerekiyor. Sadece şifre tanımlamak yetmiyor, `login` ile şifrenin sorulmasını da sağlamak gerekiyor.
- `enable secret` şifreyi hash'leyerek saklarken hat şifreleri varsayılan olarak düz metin duruyor. Yani ayarları kontrol ederken güvenlik açıklarını da görebiliyorum.

## Sonraki lab
Lab 3'te bu switch'e yönetim IP adresi verip PC0'dan telnet ile bağlanacağım, şifreleri `service password-encryption` ile gizleyeceğim ve kullanıcı adı + şifre ile giriş (`login local`) yöntemine geçeceğim.

(Lab şifreleri sadece eğitim amaçlıdır.)
