<img src="https://raw.githubusercontent.com/Kenn1b/kenn1b/main/assets/logo.svg" width="72" align="right" alt="Kenn1b">

# 🔋 UPS: säker nedstängning och omstart av NAS i Home Assistant

Två blueprints som skyddar en NAS (t.ex. TrueNAS) vid strömavbrott och **startar den automatiskt igen** när strömmen är tillbaka, utan att någon behöver trycka på en knapp.

[![Importera avstängning](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FKenn1b%2Fha-ups-nas%2Fblob%2Fmain%2Fblueprints%2Fups-nas-avstangning.yaml) **Avstängning**

[![Importera start](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FKenn1b%2Fha-ups-nas%2Fblob%2Fmain%2Fblueprints%2Fups-nas-start.yaml) **Start**

## Så fungerar det

**Strömmen går**
1. UPS:en går på batteri. Är strömmen tillbaka inom 3 minuter händer ingenting mer, och du får en notis om att avbrottet var kort.
2. Efter 3 minuter på batteri ber Home Assistant NAS:en att **stänga ner sig själv på ett kontrollerat sätt** via dess egen integration.
3. När NAS:en är avstängd, det vill säga när effekten i uttaget är under 3 W och integrationen har slutat svara, **bryts strömmen i uttaget**. Senast efter 8 minuter bryts den ändå.

**Strömmen kommer tillbaka**

4. När UPS:en haft nätström i 5 minuter **slås uttaget på**. NAS:en startar av sig själv tack vare BIOS-inställningen nedan.
5. Kom strömmen tillbaka mitt under nedstängningen fungerar det också: när uttaget till slut bryts väntar den 5 minuter och slår sedan på det igen.

En NAS som du själv har stängt av startas inte. Starten sker bara om avstängningen har körts den senaste halvtimmen.

## Varför bryta strömmen?

En dator som stängts av via operativsystemet startar inte av sig själv när strömmen kommer tillbaka, eftersom den aldrig förlorade strömmen. Men om strömmen bryts i uttaget och sedan slås på igen ser datorn det som att strömmen kom tillbaka, och med rätt BIOS-inställning startar den.

## Krav

- **UPS med NUT-integrationen** i Home Assistant (*Network UPS Tools*)
- **Home Assistant, router och switch på UPS:en.** Annars finns ingen som kan stänga ner NAS:en.
- **Smart uttag med effektmätning** till NAS:en, t.ex. ett Zigbee-uttag
- **En integration för NAS:en** som kan stänga ner den, t.ex. en TrueNAS-integration, eller ett `shell_command` med SSH
- **BIOS-inställningen** *Power on after AC loss* (heter även *Restore on AC power loss* eller *After power failure*) satt till **On / Power On**

> Testa BIOS-inställningen först: stäng av NAS:en, dra ur sladden, sätt i den igen. Startar den av sig själv är allt klart.

## ⚠️ Välj rätt UPS-sensor

NUT skapar två statussensorer, och **det är lätt att välja fel**:

| Sensor | Värde vid strömavbrott | Använd? |
|--------|------------------------|---------|
| *Status* | `On Battery, Battery Discharging` | ❌ |
| *Statusdata* | `OB DISCHRG` | ✅ |

Textsensorn *Status* slår ihop alla flaggor till en mening, så den blir sällan exakt "On Battery" eller "Online". En automation som väntar på ett exakt värde där triggar därför aldrig. Efter ett avbrott står det dessutom `Online, Battery Charging` i flera timmar medan batteriet laddas.

Blueprints letar efter flaggorna **`OB`** (på batteri) och **`OL`** (nätström) i *Statusdata*, oavsett vilka andra flaggor som står bredvid.

## Installation

1. Importera **båda** blueprints med knapparna ovan.
2. **Skapa först avstängningen** och välj:
   - UPS:ens **Statusdata**-sensor
   - **åtgärden** som stänger ner NAS:en (t.ex. TrueNAS-integrationens avstängning)
   - en **sensor från NAS:en** som blir otillgänglig när den är avstängd, t.ex. *Uptime*
   - **uttaget** och dess **effektsensor**
   - din **telefon** för notiser
3. **Skapa sedan starten** och välj samma Statusdata-sensor, samma uttag, **avstängningsautomationen** från steg 2 och din telefon.

## Inställningar

| Blueprint | Inställning | Standard |
|-----------|-------------|----------|
| Avstängning | Minuter på batteri innan nedstängning | 3 min |
| Avstängning | Effekt när NAS:en räknas som avstängd | 3 W |
| Avstängning | Längsta väntan innan strömmen bryts ändå | 8 min |
| Start | Minuter med stabil ström innan start | 5 min |

Anpassa tiderna efter hur länge din UPS räcker. NAS:en måste hinna stänga ner innan batteriet tar slut.

## Testa

Du kan prova utan att dra ur sladden. Öppna **Verktyg** (hette *Utvecklarverktyg* före 2026.8) → **Tillstånd**, välj din Statusdata-sensor och sätt värdet till `OB DISCHRG`. Det skrivs över nästa gång NUT rapporterar, oftast inom några sekunder. Kontrollera sedan automationens spår under **Automationer** → **⋮** → **Spår**.

Det riktiga testet är att dra ur UPS:ens sladd ur väggen en kväll när det passar.
