<div align="center">

# SDTransfer

**Bezpečný import fotiek, videí a zvuku z pamäťových kariet pre Windows**

Vlož kartu, vyber zábery a napíš názov akcie. SDTransfer ich skopíruje do správnych priečinkov
a každý súbor po skopírovaní overí.

### [⬇ Stiahnuť pre Windows](https://github.com/JingSpiral-Code/sdtransfer/releases/latest)

Už dostupné pre Windows 11 · Čoskoro pre macOS · [English](README.md)

</div>

https://github.com/user-attachments/assets/25e9b6e3-59f8-45b2-b5d6-a8ec04bdd296

![Výber záberov a cieľ importu](obrazky/vyber.png)

## Čo vie

- **Zoskupí zábery podľa času.** Z viacerých kamier a mikrofónov naraz, takže hneď vidíš, čo patrí k sebe.
- **Vytvorí priečinky za teba.** RAW, video a zvuk idú na svoje miesto podľa predvoľby.
- **Pamätá si, čo už je skopírované.** Pri ďalšom vložení karty ponúkne len nové zábery.
- **Povie, kedy môžeš kartu naformátovať.** Až keď je každý záber na nej skopírovaný a overený.
- **Spraví dve kópie naraz.** V predvoľbe pridaj druhý priečinok, na inom disku alebo NASe. Kartu môžeš naformátovať, až keď sú overené obe.
- **Skontroluje staré projekty.** Pri každom importe v Histórii vieš kópie overiť znova. Uvidíš, ktoré súbory chýbajú alebo sa zmenili.
- **Všimne si hodiny, ktoré meškajú.** Pri akcii aspoň na tri dni vie zistiť, že hodiny drona meškajú za fotoaparátom o celé hodiny, a ponúkne opravu času.

## Tvoje zábery sú v bezpečí

- Na kartu nikdy nezapisuje a nič z nej nemaže.
- Existujúci súbor v cieli nikdy neprepíše.
- Každú kópiu znova prečíta z disku a porovná s originálom.
- Ak sa import preruší, nabudúce pokračuje tam, kde skončil.

![Hotový import a stav kariet](obrazky/hotovo.png)

## Jednoduchý režim

Malé okno pri hodinách na rýchly import bez prezerania záberov.

| Výber | Kopírovanie | Hotovo |
|:---:|:---:|:---:|
| ![Výber v malom okne](obrazky/male-okno.png) | ![Priebeh kopírovania](obrazky/male-okno-kopiruje.png) | ![Hotový import](obrazky/male-okno-hotovo.png) |

## Inštalácia

1. Stiahni `SDTransfer_…_x64-setup.exe` z [posledného vydania](https://github.com/JingSpiral-Code/sdtransfer/releases/latest).
2. Spusti ho. Ak Windows ukáže modré okno „Windows ochránil váš počítač“, klikni na **Ďalšie informácie** a **Spustiť aj tak**. Appka zatiaľ nemá platený certifikát pre Windows.
3. Pri prvom spustení nastav, kam sa majú zábery ukladať.

Nové verzie si appka stiahne sama a nainštaluje ich, až keď to potvrdíš.

## Dobré vedieť

- Potrebuješ Windows 11 (64-bit). Appka je v slovenčine a angličtine, prepneš to v Nastaveniach.
- Číta RAW z Canonu (CR3), Sony (ARW), Nikonu (NEF) a Fujifilmu (RAF), k tomu DNG, JPG, HEIF, MP4, MOV, CRM a WAV.
- So skutočnými kartami je vyskúšaná s Canon EOS R6 Mark II, Canon EOS R6 V a DJI Mic 2. Sony, Nikon, Fujifilm a drony DJI zatiaľ len na vzorových súboroch.
- Po použití druhej kópie sa už nedá vrátiť na verziu 0.2.0.
- Zábery ani údaje o nich nikam neposiela. Na internet sa pripája len kvôli novým verziám.
- V tomto repozitári sú len inštalátory, zdrojový kód nie je verejný.
