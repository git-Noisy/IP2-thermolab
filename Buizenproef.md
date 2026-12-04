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

-  Maarten Franken    6589618
-  Collin van Leeuwen 6329535
-  Teike Conijn       6799663


**Titel van het experiment:**  Koelen van metalen buis


**Datum:** 02-01-2026


**Doel van het experiment:**  
In dit experiment bepalen we de karakteristieke tijd waarin een metalen buis afkoelt.

In het boek wordt in hoofdstuk 2 geschreven over warmtetransport. Dat kan op drie manieren plaatsvinden. Het is niet eenvoudig om deze drie verschillende vormen uit elkaar te houden. In het vak 'Fysische Transportverschijnselen', dat in het tweede jaar wordt gegeven, zal je zien dat de natuurkunde achter deze verschillende vormen van warmtetransport ook best ingewikkeld is. 

```{exercise}
:label: ex-buis-1
Welke vormen van warmtetransport bestaan er?
```

```{solution} ex-buis-1
Geleiding, stroming en straling.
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
$-\tau\dot{T}(t) = (T(0)-T_0)e^{\frac{-t}{\tau}}$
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
$\dot{Q} \approx \epsilon * \sigma * A* 4T_0^3 * \Delta T$
```

```{exercise} 
:label: ex-buis-4
Hoe groot is de fout in het warmtetransport door straling die we maken voor het temperatuurbereik waarin we deze proef uitvoeren? (We verwarmen de buis tijdens dit experiment ongeveer 30 graden.)
```

```{solution} ex-buis-4
We vergelijken de exacte stralingswarmtestroom met de gelineariseerde benadering:

$$\dot{Q}_{s,\text{exact}} = \epsilon \sigma A \left((T_0 + \Delta T)^4 - T_0^4\right), \qquad \dot{Q}_{s,\text{ben}} = \epsilon \sigma A \cdot 4 T_0^3 \Delta T$$



$$\text{relatieve fout} = \frac{\dot{Q}_{s,\text{exact}} - \dot{Q}_{s,\text{ben}}}{\dot{Q}_{s,\text{exact}}} = 1 - \frac{4 T_0^3 \Delta T}{(T_0 + \Delta T)^4 - T_0^4}$$

Invullen van $T_0 = 294{,}15\text{ K}$ en $\Delta T = 30\text{ K}$ geeft:

$$\frac{4 \cdot (294{,}15)^3 \cdot 30}{(324{,}15)^4 - (294{,}15)^4} \approx \frac{3{,}054 \times 10^9}{3{,}551 \times 10^9} \approx 0{,}860$$

De relatieve fout bedraagt dus:

$$1 - 0{,}860 = 0{,}140 \approx 14\%$$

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
Buis 1: H = 5.20
Buis 2: H = 10.19
Buis 3: H = 15.24
Binnen_Diameter: 4.68 cm
Buiten_Diameter: 4.84 cm
Dikte: 0.16 cm
Materiaal: Messing

A = 2 × π × l × (R + r) + 2 × π × (R² - r²)

$A_1 = 157.91 cm² $
$A_2 = 307.15 cm²$
$A_3 = 458.19 cm²$

Buis 1: $C_1 = 38{,}6\text{ J/K}$
Buis 2: $C_2 = 76{,}4\text{ J/K}$
Buis 3: $C_3 = 114{,}5\text{ J/K}$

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



**Onafhankelijke variabele:**  
De lengte $L$ van de buis ($L_1 = 5{,}20\text{ cm}$, $L_2 = 10{,}19\text{ cm}$ en $L_3 = 15{,}24\text{ cm}$), evenals het wel of niet plaatsen van het houten dekseltje boven op de buis.

**Afhankelijke variabele:**  
De afhankelijke waarde die je bepaalt bij elke meting is $h$ zoals gedefinieerd in de formules hierboven.
**Gecontroleerde variabelen:**  
* Het materiaal van de buis.
* De buitendiameter ($D = 4{,}84\text{ cm}$), binnendiameter ($d = 4{,}68\text{ cm}$) en wanddikte ($0{,}16\text{ cm}$) van de buis.
* De verticale oriëntatie van de buis in de thermisch geïsoleerde grijparm en de positie van het thermokoppel aan de onderkant van de buis.
* De omgevingstemperatuur van de ruimte ($T_0 = 21{,}0^\circ\text{C}$) en de verhitting vooraf met de föhn.


**Setup (tekening of foto):**  



**Notities:**  





## Resultaten

**Metingen**

```python
# Measurements: Explain the names of variables provide only raw data in np.arrays!
#Raw measurements 
A_1 = 157.91 
A_2 = 307.15
A_3 = 458.19 


times = np.array([ 0, 30, 60, 90, 120, 150, 180, 210, 240, 270, 300, 330, 360, 390, 420, 450, 480, 510, 540, 570, 600])
#Begin temp: 21.0
one_open_temps = np.array([ 66.0, 61.5, 57.2, 53.3, 49.9, 47.1, 44.6, 42.4, 40.5, 38.8, 37.4, 36.0, 35.0, 33.9, 32.9, 32.3, 31.5, 30.8, 30.2, 29.7, 29.1])
one_close_temps = np.array([ 62.0, 58.6, 55.3, 52.3, 49.7, 47.2, 45.2, 43.5, 41.8, 40.6, 39.2, 37.9, 36.9, 35.9, 35.0, 34.1, 33.5, 32.8, 32.1, 31.4, 30.7])

two_open_temps = np.array([ 61.0, 59.6, 57.8, 55.2, 53.0, 48.4, 46.3, 44.2, 41.0, 39.1, 37.3, 36.6, 35.4, 34.7, 33.8, 33.0, 32.3, 31.7, 31.1, 30.5, 30.2])
two_close_temps = np.array([70.0, 66.9, 63.6, 60.9, 58.5, 56.5, 54.6, 52.5, 51.1, 49.9, 48.3, 46.7, 45.3, 44.1, 42.7, 41.6, 41.1, 40.5, 39.6, 38.3, 37.5])

three_open_temps = np.array([60.0, 57.0, 54.1, 51.4, 49.0, 46.6, 44.8, 43.1, 41.4, 40.2, 38.7, 37.9, 36.9, 36.0, 35.1, 34.4, 33.8, 33.1, 32.5, 32.0, 31.7])
three_close_temps = np.array([60.0, 58.5, 56.9, 55.1, 53.3, 51.4, 49.8, 48.4, 46.9, 45.6, 44.4, 43.3, 42.3, 41.3, 40.4, 39.4, 38.6, 37.9, 37.1, 36.2, 35.8])

A_1 = 157.91e-4
A_2 = 307.15e-4
A_3 = 458.19e-4



warmtecapaciteit_1 = 3.8e2 * 101.5e-3
warmtecapaciteit_2 = 3.8e2 * 201.0e-3
warmtecapaciteit_3 = 3.8e2 * 301.3e-3

```

```python

```

**Notities:**  


**Verwerking**





```python
#Plotten
dT_one_open = one_open_temps - 21
dT_one_close = one_close_temps - 21
dT_two_open = two_open_temps - 21
dT_two_close = two_close_temps - 21
dT_three_open = three_open_temps - 21
dT_three_close = three_close_temps - 21


plt.figure()
plt.plot(times, dT_one_open, "k-")
plt.plot(times, dT_one_close, "b-")
plt.show()


plt.figure()
plt.plot(times, dT_two_open, "k-")
plt.plot(times, dT_two_close, "b-")
plt.show()


plt.figure()
plt.plot(times, dT_three_open, "k-")
plt.plot(times, dT_three_close, "b-")
plt.show()
```

```python
#fitten

def exp_decay(t, dT0, tau):
    return dT0 * np.exp(-t / tau)

x_range = np.arange(0,600, 0.01)


popt1, pcov1 = curve_fit(exp_decay, times, dT_one_open, p0=[dT_one_open[0], 100.0])
dT0_fit1, tau_fit1 = popt1
tau_err1 = np.sqrt(np.diag(pcov1))[1]



plt.figure()
plt.plot(times, dT_one_open, "k.", label="Meting 1 (open)")
plt.plot(x_range, exp_decay(x_range, *popt1), "b-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit1)

#meting 1 closed
popt_close1, pcov_close1 = curve_fit(
    exp_decay, times, dT_one_close, p0=[dT_one_close[0], 100.0])
dT0_fit1_close, tau_fit1_close = popt_close1
tau_err1_close = np.sqrt(np.diag(pcov_close1))[1]

plt.figure()
plt.plot(times, dT_one_close, "k.", label="Meting 1 (gesloten)")
plt.plot(x_range, exp_decay(x_range, *popt_close1), "r-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit1_close)

# Meting 2 open
popt2, pcov2 = curve_fit(exp_decay, times, dT_two_open, p0=[dT_two_open[0], 100.0])
dT0_fit2, tau_fit2 = popt2
tau_err2 = np.sqrt(np.diag(pcov2))[1]

plt.figure()
plt.plot(times, dT_two_open, "k.", label="Meting 2 (open)")
plt.plot(x_range, exp_decay(x_range, *popt2), "b-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit2)

# Meting 2 closed
popt_close2, pcov_close2 = curve_fit(
    exp_decay, times, dT_two_close, p0=[dT_two_close[0], 100.0]
)
dT0_fit2_close, tau_fit2_close = popt_close2
tau_err2_close = np.sqrt(np.diag(pcov_close2))[1]

plt.figure()
plt.plot(times, dT_two_close, "k.", label="Meting 2 (gesloten)")
plt.plot(x_range, exp_decay(x_range, *popt_close2), "r-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit2_close)

# Meting 3 open
popt3, pcov3 = curve_fit(exp_decay, times, dT_three_open, p0=[dT_three_open[0], 100.0])
dT0_fit3, tau_fit3 = popt3
tau_err3 = np.sqrt(np.diag(pcov3))[1]

plt.figure()
plt.plot(times, dT_three_open, "k.", label="Meting 3 (open)")
plt.plot(x_range, exp_decay(x_range, *popt3), "b-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit3)

# Meting 3 closed
popt_close3, pcov_close3 = curve_fit(
    exp_decay, times, dT_three_close, p0=[dT_three_close[0], 100.0]
)
dT0_fit3_close, tau_fit3_close = popt_close3
tau_err3_close = np.sqrt(np.diag(pcov_close3))[1]

plt.figure()
plt.plot(times, dT_three_close, "k.", label="Meting 3 (gesloten)")
plt.plot(x_range, exp_decay(x_range, *popt_close3), "r-", label="Exponentiële fit")
plt.xlabel("Tijd t (s)")
plt.ylabel("Temperatuurverschil ΔT (K)")
plt.legend()
plt.show()

print(tau_fit3_close)

```

```python
#h's berekenen

h_one_open = (warmtecapaciteit_1) / (tau_fit1 * A_1)
h_one_close = (warmtecapaciteit_1) / (tau_fit1_close * A_1)

print(h_one_open)
print(h_one_close)

h_two_open = (warmtecapaciteit_2) / (tau_fit2 * A_2)
h_two_close = (warmtecapaciteit_2) / (tau_fit2_close * A_2)

print(h_two_open)
print(h_two_close)

h_three_open = (warmtecapaciteit_3) / (tau_fit3 * A_3)
h_three_close = (warmtecapaciteit_3) / (tau_fit3_close * A_3)

print(h_three_open)
print(h_three_close)


```

```python
#onzekerheden berekenen
sigma_schuifmaat = 0.05e-3
sigma_m = 0.05e-3
L_1 = 5.20e-2
L_2 = 10.19e-2
L_3 = 15.24e-2
D = 4.84e-2
d = 4.68e-2

c_messing = 3.8e2


def sigma_A_hoogte(D, d, L, sigma=sigma_schuifmaat):
    dA_dD = np.pi * L + np.pi * D
    dA_dd = np.pi * L - np.pi * d
    dA_dL = np.pi * (D + d)
    return np.sqrt(
        (dA_dD * sigma) ** 2 + (dA_dd * sigma) ** 2 + (dA_dL * sigma) ** 2
    )


sigma_A_1 = sigma_A_hoogte(D, d, L_1)
sigma_A_2 = sigma_A_hoogte(D, d, L_2)
sigma_A_3 = sigma_A_hoogte(D, d, L_3)


u_C1 = c_messing * sigma_m
u_C2 = c_messing * sigma_m
u_C3 = c_messing * sigma_m



def u_h(h_val, C_val, u_C, tau_val, u_tau, A_val, u_A):
    return h_val * np.sqrt(
        (u_C / C_val) ** 2 + (u_tau / tau_val) ** 2 + (u_A / A_val) ** 2
    )


# Buis 1 
u_h_one_open = u_h(h_one_open, warmtecapaciteit_1, u_C1, tau_fit1, tau_err1, A_1, sigma_A_1)

u_h_one_close = u_h(h_one_close, warmtecapaciteit_1, u_C1, tau_fit1_close, tau_err1_close, A_1, sigma_A_1)
    
# Buis 2 
u_h_two_open = u_h(h_two_open, warmtecapaciteit_2, u_C2, tau_fit2, tau_err2, A_2, sigma_A_2)

u_h_two_close = u_h(h_two_close, warmtecapaciteit_2, u_C2, tau_fit2_close, tau_err2_close, A_2, sigma_A_2,)

# Buis 3 
u_h_three_open = u_h(h_three_open, warmtecapaciteit_3, u_C3, tau_fit3, tau_err3, A_3, sigma_A_3)

u_h_three_close = u_h(h_three_close, warmtecapaciteit_3, u_C3, tau_fit3_close, tau_err3_close, A_3, sigma_A_3,)

print(f"u_C = {u_C1:.4f} J/K")
print(f"h_one_open   = {h_one_open:.2f} ± {u_h_one_open:.2f} W/(m^2 K)")
print(f"h_one_close  = {h_one_close:.2f} ± {u_h_one_close:.2f} W/(m^2 K)")
print(f"h_two_open   = {h_two_open:.2f} ± {u_h_two_open:.2f} W/(m^2 K)")
print(f"h_two_close  = {h_two_close:.2f} ± {u_h_two_close:.2f} W/(m^2 K)")
print(f"h_three_open = {h_three_open:.2f} ± {u_h_three_open:.2f} W/(m^2 K)")
print(f"h_three_close = {h_three_close:.2f} ± {u_h_three_close:.2f} W/(m^2 K)")



```

<!-- #region -->
## Conclusie
Uit de exponentiële fits van de afkoelcurves volgen de volgende waarden voor de warmteoverdrachtscoëfficiënt $h$:
* **Buis 1 ($L_1 = 5.20\text{ cm}$):** $h_{\text{open}} = (7.67 \pm 0.17)\text{ W/(m}^2\text{K)}$ en $h_{\text{gesloten}} = (6.14 \pm 0.12)\text{ W/(m}^2\text{K)}$
* **Buis 2 ($L_2 = 10.19\text{ cm}$):** $h_{\text{open}} = (6.98 \pm 0.20)\text{ W/(m}^2\text{K)}$ en $h_{\text{gesloten}} = (4.57 \pm 0.07)\text{ W/(m}^2\text{K)}$
* **Buis 3 ($L_3 = 15.24\text{ cm}$):** $h_{\text{open}} = (5.89 \pm 0.14)\text{ W/(m}^2\text{K)}$ en $h_{\text{gesloten}} = (4.20 \pm 0.03)\text{ W/(m}^2\text{K)}$


Uit deze gevonden waarden is mooi te zien dat naarmate de lengte van de buis toeneemt $h$ kleiner zal worden. Daarnaast heeft het toevoegen van een deksel het effect dat de luchtstroom aan de bovenkant van de buis bloeert en daarmee isoleert, hierdoor koelt de buis minder snel af.

<!-- #endregion -->

## Andere notities, opmerkingen, verklaringen, ideeen etc





Klaar? Lever de markdown file in.
