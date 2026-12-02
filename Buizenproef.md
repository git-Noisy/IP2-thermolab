---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.6
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

# Labjournaal buizenproef

## Algemeen
In een jupyter labjournaal maak je gebruik van markdown. Voor veel gebruikte notaties, [check de documentatie](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html).


```python
#import necessary libraries
import matplotlib.pyplot as plt
import numpy as np
from scipy.optimize import curve_fit 
```

**Namen & studentnummer**

-  
- 


**Titel van het experiment:**  Koelen van metalen buis


**Datum:**  


**Doel van het experiment:**  
In dit experiment bepalen we de karakteristieke tijd waarin een metalen buis afkoelt.

In het boek wordt in hoofdstuk 2 geschreven over warmtetransport. Dat kan op drie manieren plaatsvinden. Het is niet eenvoudig om deze drie verschillende vormen uit elkaar te houden. In het vak 'Fysische Transportverschijnselen', dat in het tweede jaar wordt gegeven, zal je zien dat de natuurkunde achter deze verschillende vormen van warmtetransport ook best ingewikkeld is. 

```{exercise}
:label: ex-buis-1
Welke vormen van warmtetransport bestaan er?
```

```{solution} ex-buis-1

```
In deze proef proberen we een inschatting te maken van de ordegrootte van de verschillende vormen van warmtetransport bij de koeling van een metalen buis aan lucht. 

## Voorbereiding

Lees de theorie en de methode sectie. Beantwoord de vragen.


**Theorie:**  

Volgens [Newton's wet van afkoeling](https://nl.wikipedia.org/wiki/Afkoelingswet_van_Newton) is de snelheid waarmee een voorwerp afkoelt evenredig met het verschil in de temperatuur van het voorwerp ($T$) en de omgeving ($T_0$). We kunnen dit schrijven als:

$$
    \dot{Q}(t) = -hA(T(t) - T_0),
$$

waarin 

- $\dot{Q}$ de warmtestroom in $\mathrm{W}$,
- $A$ het oppervlak waardoor koeling optreedt in $\mathrm{m}^2$,
- $h$ de warmteoverdrachtscoëfficiënt in $\mathrm{W/(m^2 K)}$.

Dit levert de differentiaalvergelijking

$$
    C\dot{T}(t) = -hA(T(t) - T_0),
$$

met $C$ de warmtecapaciteit in $\mathrm{J/kg}$. Herschrijven met $\tau = \frac{C}{hA}$ levert:

$$
    -\tau\dot{T}(t) = T(t) - T_0,
$$ (eq:dv1)

met als oplossing:

$$
    T(t) - T_0 = (T(0) - T_0)\text{e}^{-t/\tau}.
$$ (eq:dv1_opl)

We kunnen hieruit dus concluderen dat $\tau$ de karakteristieke tijdsduur is waarin de temperatuur van de buis een factor $\text{e}$ verlaagd ten opzichte van de omgevingstemperatuur. 

```{exercise} Oplossing DV controleren 
:label: ex-buis-2
Controleer bovenstaande door vergelijking [](#eq:dv1_opl) te substitueren in [](#eq:dv1).
```

```{solution} ex-buis-2

```

We zijn hier voor het gemak uitgegaan van een $h$ die onafhankelijk is van de temperatuur. We weten echter dat warmtetransport door straling niet lineair gaat, maar als 

$$
    \dot{Q}_s = \epsilon \sigma A (T^4 - T_0^4).
$$ 

Voor kleine temperatuurverschillen ($\Delta T = T - T_0$) is dit te vereenvoudigen tot

$$
    \dot{Q}_s = \epsilon \sigma A ((T_0+\Delta T)^4 - T_0^4) \approx \epsilon \sigma 4A T_0^3 \Delta T.
$$

Zolang $\Delta T$ relatief klein is ten opzichte van $T_0$, kunnen we $h$ dus inderdaad als een constante beschouwen. 

```{exercise} Uitwerken
:label: ex-buis-3

Laat zien dat bovenstaande geldt door eerst $(T_0+\Delta T)^4$ uit te schrijven, te substitueren en dan te bedenken dat $\Delta T$ klein is en $\Delta T^2$ dus nog kleiner. Je mag natuurlijk ook een Taylor-expansie maken.
```

```{solution} ex-buis-3

```

```{exercise} 
:label: ex-buis-4
Hoe groot is de fout in het warmtetransport door straling die we maken voor het temperatuurbereik waarin we deze proef uitvoeren? (We verwarmen de buis tijdens dit experiment ongeveer 30 graden.)
```

```{solution} ex-buis-4

```



**Meetinstrumenten en instellingen:**  

```{figure} buizenproef.png
:width: 40%

Een van de orientaties van de opstelling.
```

De volgende onderdelen worden bij de opstelling geleverd:

- standaard met twee thermisch geïsoleerde grijparmen
- Drie metalen buizen met los, rond houten deksel
- thermometer (thermokoppel)
- geleidende tape en knijper voor bevestigen thermokoppel op buis
- föhn voor het verhitten van de buid (gedeeld met lokaal)
- (evt) schuifmaat voor bepalen dimensies buis
- (evt) weegschaal voor bepalen massa buis (gedeeld met lokaal)

De temperatuur wordt vaak bepaald met behulp van een thermokoppel. Dit is niets anders dan een verbinding tussen twee draden van een verschillend metaal (of legering). De verschillende elektrische eigenschappen van de metalen zorgt voor een temperatuurafhankelijk spanningsverschil. Door deze elektrische spanning precies te meten, kan je de temperatuur bepalen. Dit is een kwetsbaar type meting, omdat de spanning relatief klein is. 

```{note}
Trek daarom niet aan het thermokoppel en laat het 'balletje' op het einde van de draad netjes contact maken met de buis. 
```

Je kan de meting ook doen met de infraroodsensor van de thermometer, maar oneffenheden op het metaaloppervlak beinvloeden deze meting nogal sterk, zodat dit type meting foutgevoeliger is. 

```{figure} buizenproef1.png
:width: 40%

Een andere orientatie van de buis, en ander materiaal soort.
```


## Uitvoering


**IJking**

Het thermokoppel is al door de fabriek geijkt en de non-lineaire fit voor de berekening van de temperatuur is in de hardware van de thermometer verwerkt. Je hoeft hier niets voor te doen. 

**Methode**  

De sets van buizen variëren elk in 1 van de 4 volgende eigenschappen:

- de diameter van de buis
- de lengte van de buis
- de wanddikte van de buis
- het materiaal van de buis

Kies een set van drie buizen die variëert in één van de vier eigenschappen. 

Van de gebruikte metalen is het volgende bekend:

| Materiaal | kleur | $\rho$ in $\text{kg/m}^3$ | $C$ in $\text{J} / \text{(kg K)}$ | $\epsilon$ |
| --------- | ----- | --------- | ------------------ | ---|
| messing   | gelig | 8.73E3    | 3.8E2 | 0.6 |
| aluminium | witgrijs | 2.7E3     | 8.8E2 |  0.2 |
| staal     | grijs | 7.9E3     | 4.7E2 |  0.8 |

```{exercise} constanten
:label: ex-buis-5
Wat is het oppervlak van de buis (de cilinderwand plus de oppervlakken van de twee gaten)?
Wat is de waarde van de warmtecapaciteit in J/K van de drie buizen die je gekozen hebt?
```

```{solution} ex-buis-5

```

Plaats de eerste buis met de as verticaal in de grijparm met isolatieschoentjes. Positioneer de grijparm op een goede hoogte, zodat de thermometer op tafel kan liggen zonder dat de kabel van het thermokoppel strak staat. Plak het balletje van het thermokoppel vast aan de onderkant van de buis. Doe dit met geleidende tape en klem die vervolgens vast met een knijper. Meet nu de omgevingstemperatuur van de buis. 

```{note} 
Pas op het metalen mondstuk van de föhn. Je kan je hier gemakkelijk aan branden!
```

Voer vervolgens de volgende stappen uit:

1. Verhit de buis door hier met de föhn op te blazen. Laat de buis een temperatuur tussen de 50 en 60 $^{\circ}$ C bereiken. 
2. Bepaal hoe de tempaeratuur afneemt als functie van de tijd door gedurende tien minuten de temperatuur van de buis te meten. 
3. Doe dit voor de buis met en zonder houten dekseltje. 
4. Herhaal deze twee metingen voor de drie buizen in de set.

Bereken nu voor de zes situaties de waarde van $h$. Deel je resultaten met de andere groepjes die tegelijkertijd hebben gemeten. Vergelijk de resultaten van alle buizen. Kan je op basis van fysische en experimentele argumenten beredeneren wat de bijdrage is van de geleiding, convectie en straling op de waarde van $h$ en hoe deze verandert als functie van diameter, lengte en dikte? 

```{note}
De conclusie over de bijdrage van de verschillende termen aan $h$ is heel onzeker. Over de trend kan je dus dus ook niet veel meer dan steigend of dalend.
```

**Onzekerheidsbepaling**  



**Onafhankelijke variable:**  
Kijk naar de drie buizen en bepaal wat voor deze serie de onafhankelijke variabele is.

**Afhankelijke variable:**  
De afhankelijke waarde die je bepaalt bij elke meting is $h$ zoals gedefinieerd in de formules hierboven.

**Gecontroleerde variablen:**  
Bepaal welke variabelen voor jouw serie gecontroleerd zijn.


**Setup (tekening of foto):**  



**Notities:**  





## Resultaten

**Metingen**

```python jupyter={"outputs_hidden": true}
# Measurements: Explain the names of variables provide only raw data in np.arrays!
#Raw measurements 

times = np.array([ , , , , ])
one_open_temps = np.array([ , , , , ])
one_close_temps = np.array([ , , , , ])
two_open_temps = np.array([ , , , , ])
two_close_temps = np.array([ , , , , ])
three_open_temps = np.array([ , , , , ])
three_close_temps = np.array([ , , , , ])

buitenopperlvak = 
warmtecapaciteit = 

# fit tau

h_one_open = (warmtecapaciteit) / (tau_exp * buitenoppervlak)

```

**Notities:**  


**Verwerking**





```python jupyter={"outputs_hidden": true}

```

## Conclusie



## Andere notities, opmerkingen, verklaringen, ideeen etc





Klaar? Lever de markdown file in.

```python

```
