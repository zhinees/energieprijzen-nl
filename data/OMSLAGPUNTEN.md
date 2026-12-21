# Omslagpunten

Berekend op 2026-11-23 uit [`leveranciers.json`](leveranciers.json), bij elke nieuwe tariefwijziging opnieuw. Alle bedragen zijn inclusief btw.

Alleen het deel van de rekening dat per leverancier verschilt telt mee: **vaste kosten × 12 + verbruik × inkoopopslag** (met zonnepanelen ook **− teruglevering × terugleverCorrectie**, zie onderaan). Marktprijs, energiebelasting en netbeheerkosten zijn bij iedereen gelijk en veranderen een omslagpunt dus niet. Leveranciers die hun vaste kosten of opslag niet publiceren, tellen niet mee.

Reken je eigen situatie door met `npm run rekenhulp -- --stroom 2500 --gas 1000`.

## Stroom

- Vaste kosten: € 71,87 – € 102,85 per jaar (verschil € 30,98)
- Inkoopopslag: € 0,0100 – € 0,0253 per kWh (verschil € 0,0153)
- **Omslagpunt: 2.027 kWh per jaar**. Onder dit verbruik wegen de verschillen in vaste kosten zwaarder, erboven de verschillen in opslag.

Goedkoopste leverancier per jaarverbruik:

| Verbruik (kWh/jaar) | Goedkoopste |
| --- | --- |
| 0 – 3 | Energiek |
| 3 – 625 | Vattenfall (FlexPrijs) |
| 625 en meer | Powerpeers |

Omslagpunt per paar (onder het omslagpunt is de eerste goedkoper, erboven de tweede):

| Lagere vaste kosten | Lagere opslag | Omslagpunt (kWh/jaar) |
| --- | --- | --- |
| Energiek | Vattenfall (FlexPrijs) | 3 |
| Energiedirect | Vandebron | 11 |
| Tibber | Vandebron | 20 |
| Budget Thuis (Budget Energie) | Vandebron | 21 |
| Essent | EnergyZero | 42 |
| Essent | Greenchoice | 42 |
| Energiedirect | Frank Energie | 51 |
| NextEnergy | Zonopnaam Energie | 106 |
| Live Energy | Powerpeers | 169 |
| Mega | Powerpeers | 294 |
| Pure Energie | Powerpeers | 300 |
| Energiek | Powerpeers | 390 |
| Live Energy | Zonneplan | 571 |
| Vattenfall (FlexPrijs) | Powerpeers | 625 |
| Essent | Zonopnaam Energie | 1.150 |
| Live Energy | Vandebron | 1.233 |
| Essent | NextEnergy | 1.402 |
| Essent | ANWB Energie | 1.665 |
| Zonneplan | Vandebron | 1.788 |
| Live Energy | Budget Thuis (Budget Energie) | 1.790 |
| Live Energy | Tibber | 1.819 |
| Live Energy | Frank Energie | 1.884 |
| NextEnergy | ANWB Energie | 2.040 |
| EnergyZero | Zonopnaam Energie | 2.440 |
| Greenchoice | Zonopnaam Energie | 2.440 |
| EnergyZero | ANWB Energie | 2.715 |
| Greenchoice | ANWB Energie | 2.715 |
| Live Energy | Energiedirect | 3.049 |
| Zonopnaam Energie | ANWB Energie | 3.059 |
| Mega | Vandebron | 3.600 |
| Eneco | ANWB Energie | 3.622 |
| Pure Energie | Vandebron | 3.793 |
| Energiek | Vandebron | 3.985 |
| Eneco | Zonopnaam Energie | 3.990 |
| EnergyZero | NextEnergy | 4.141 |
| Greenchoice | NextEnergy | 4.141 |
| Zonneplan | Budget Thuis (Budget Energie) | 4.229 |
| Zonneplan | Tibber | 4.440 |
| Live Energy | easyEnergy | 4.711 |
| Live Energy | ANWB Energie | 4.742 |
| easyEnergy | ANWB Energie | 4.762 |
| Zonneplan | Frank Energie | 4.865 |
| Live Energy | Zonopnaam Energie | 5.523 |
| Eneco | NextEnergy | 6.030 |
| easyEnergy | Zonopnaam Energie | 6.606 |
| Energiedirect | ANWB Energie | 7.248 |
| Live Energy | NextEnergy | 7.275 |
| Live Energy | Eneco | 9.268 |
| Live Energy | EnergyZero | 9.775 |
| Live Energy | Greenchoice | 9.775 |
| Eneco | EnergyZero | 10.909 |
| Eneco | Greenchoice | 10.909 |
| Zonneplan | ANWB Energie | 13.500 |
| easyEnergy | NextEnergy | 15.231 |
| Energiek | Pure Energie | 18.718 |
| Energiedirect | Zonopnaam Energie | 22.636 |
| Mega | Budget Thuis (Budget Energie) | 45.120 |
| Essent | OM | nieuwe energie | 46.321 |
| Mega | Tibber | 75.200 |
| Energiek | Budget Thuis (Budget Energie) | 93.101 |
| Frank Energie | ANWB Energie | 120.000 |
| Pure Energie | Budget Thuis (Budget Energie) | 125.333 |
| Mega | ANWB Energie | 196.000 |
| Energiek | Tibber | 414.138 |
| Zonneplan | Zonopnaam Energie | 599.714 |
| Energiek | ANWB Energie | 1.038.966 |

## Gas

- Vaste kosten: € 65,88 – € 117,00 per jaar (verschil € 51,12)
- Inkoopopslag: € 0,0600 – € 0,1298 per m³ (verschil € 0,0698)
- **Omslagpunt: 733 m³ per jaar** (was 731 m³ op 2026-10-19). Onder dit verbruik wegen de verschillen in vaste kosten zwaarder, erboven de verschillen in opslag.

Goedkoopste leverancier per jaarverbruik:

| Verbruik (m³/jaar) | Goedkoopste |
| --- | --- |
| 0 – 399 | Energiedirect |
| 399 en meer | Energiek |

Omslagpunt per paar (onder het omslagpunt is de eerste goedkoper, erboven de tweede):

| Lagere vaste kosten | Lagere opslag | Omslagpunt (m³/jaar) |
| --- | --- | --- |
| easyEnergy | EnergyZero | 109 |
| easyEnergy | Greenchoice | 109 |
| easyEnergy | Zonopnaam Energie | 120 |
| Pure Energie | Zonneplan | 126 |
| Pure Energie | Powerpeers | 142 |
| Tibber | Live Energy | 197 |
| Eneco | EnergyZero | 202 |
| Eneco | Greenchoice | 202 |
| easyEnergy | NextEnergy | 234 |
| Eneco | Zonopnaam Energie | 242 |
| Frank Energie | EnergyZero | 260 |
| Frank Energie | Greenchoice | 260 |
| Frank Energie | Zonopnaam Energie | 331 |
| Vandebron | EnergyZero | 354 |
| Vandebron | Greenchoice | 354 |
| Tibber | Zonneplan | 374 |
| easyEnergy | OM | nieuwe energie | 379 |
| Energiedirect | Energiek | 399 |
| Pure Energie | Budget Thuis (Budget Energie) | 451 |
| Eneco | NextEnergy | 462 |
| Vandebron | Zonopnaam Energie | 498 |
| Tibber | Powerpeers | 499 |
| Live Energy | Zonneplan | 511 |
| easyEnergy | ANWB Energie | 623 |
| Frank Energie | NextEnergy | 625 |
| Pure Energie | EnergyZero | 723 |
| Pure Energie | Greenchoice | 723 |
| Eneco | OM | nieuwe energie | 763 |
| Tibber | Budget Thuis (Budget Energie) | 836 |
| Pure Energie | Zonopnaam Energie | 910 |
| Vandebron | NextEnergy | 914 |
| Live Energy | Powerpeers | 923 |
| Frank Energie | OM | nieuwe energie | 1.047 |
| Live Energy | Budget Thuis (Budget Energie) | 1.054 |
| Powerpeers | Budget Thuis (Budget Energie) | 1.096 |
| Pure Energie | NextEnergy | 1.164 |
| Eneco | ANWB Energie | 1.182 |
| Tibber | EnergyZero | 1.352 |
| Tibber | Greenchoice | 1.352 |
| Zonneplan | Budget Thuis (Budget Energie) | 1.480 |
| Frank Energie | ANWB Energie | 1.556 |
| Vandebron | OM | nieuwe energie | 1.568 |
| Pure Energie | OM | nieuwe energie | 1.592 |
| Pure Energie | Vandebron | 1.634 |
| Live Energy | EnergyZero | 1.785 |
| Live Energy | Greenchoice | 1.785 |
| Pure Energie | ANWB Energie | 2.000 |
| Powerpeers | EnergyZero | 2.098 |
| Powerpeers | Greenchoice | 2.098 |
| Tibber | Zonopnaam Energie | 2.135 |
| Vandebron | ANWB Energie | 2.166 |
| Essent | Budget Thuis (Budget Energie) | 2.542 |
| Tibber | NextEnergy | 2.567 |
| Zonneplan | EnergyZero | 2.970 |
| Zonneplan | Greenchoice | 2.970 |
| Live Energy | Zonopnaam Energie | 3.597 |
| Tibber | OM | nieuwe energie | 3.709 |
| Tibber | ANWB Energie | 3.906 |
| Live Energy | NextEnergy | 4.084 |
| OM | nieuwe energie | ANWB Energie | 4.422 |
| Essent | EnergyZero | 4.806 |
| Essent | Greenchoice | 4.806 |
| Live Energy | ANWB Energie | 5.620 |
| Live Energy | OM | nieuwe energie | 6.436 |
| Powerpeers | Zonopnaam Energie | 6.701 |
| Powerpeers | NextEnergy | 6.735 |
| Zonopnaam Energie | NextEnergy | 6.826 |
| Powerpeers | ANWB Energie | 7.925 |
| Zonopnaam Energie | ANWB Energie | 8.820 |
| NextEnergy | ANWB Energie | 9.600 |
| Pure Energie | Frank Energie | 11.515 |
| Vattenfall (FlexPrijs) | Budget Thuis (Budget Energie) | 12.048 |
| Zonneplan | ANWB Energie | 13.125 |
| Powerpeers | OM | nieuwe energie | 13.262 |
| Energiedirect | Budget Thuis (Budget Energie) | 18.000 |
| Zonneplan | NextEnergy | 20.880 |
| Essent | ANWB Energie | 23.500 |
| Zonneplan | Zonopnaam Energie | 107.214 |
| Vattenfall (FlexPrijs) | EnergyZero | 393.913 |
| Vattenfall (FlexPrijs) | Greenchoice | 393.913 |
| Energiedirect | EnergyZero | 482.400 |
| Energiedirect | Greenchoice | 482.400 |
| Energiedirect | Vattenfall (FlexPrijs) | 1.500.000 |

## Teruglevering (zonnepanelen)

Met zonnepanelen telt ook de `terugleverCorrectie` mee: per jaar betaal je *teruglevering × correctie* (negatief = kosten, positief = bonus). Bij een vaste hoeveelheid teruglevering werkt dat als een extra vast bedrag per jaar, dus het verschuift de omslagpunten van stroom.

- terugleverCorrectie: € -0,0303 – € 0,0200 per kWh (verschil € 0,0503)
- **Omslagpunt: 616 kWh teruglevering per jaar**. Lever je meer terug, dan wegen de verschillen in terugleverCorrectie zwaarder dan de verschillen in vaste kosten.

Goedkoopste stroomleverancier per verbruik, bij deze hoeveelheden teruglevering:

| Teruglevering (kWh/jaar) | Verbruik (kWh/jaar) | Goedkoopste |
| --- | --- | --- |
| 1.000 | 0 – 3.000 | Zonneplan |
| 1.000 | 3.000 en meer | Powerpeers |
| 2.000 | 0 – 6.000 | Zonneplan |
| 2.000 | 6.000 en meer | Powerpeers |
| 4.000 | 0 – 12.000 | Zonneplan |
| 4.000 | 12.000 en meer | Powerpeers |

## Geschiedenis

| Datum | Omslagpunt stroom | Omslagpunt gas | Omslagpunt teruglevering |
| --- | --- | --- | --- |
| 2026-11-23 | 2.027 kWh | 733 m³ | 616 kWh |
| 2026-10-19 | 2.027 kWh | 731 m³ | 616 kWh |
| 2026-10-12 | 3.142 kWh | 731 m³ | 955 kWh |
| 2026-09-30 | 2.027 kWh | 731 m³ | 616 kWh |
| 2026-09-26 | 3.297 kWh | 1.005 m³ | 687 kWh |
| 2026-09-26 | 3.297 kWh | 1.152 m³ | 687 kWh |
| 2026-09-24 | 1.642 kWh | 309 m³ | 274 kWh |
