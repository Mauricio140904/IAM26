Repo: https://github.com/Mauricio140904/IAM26.git

## Task a:
Bei einem pmin von 0.01 ist das beobachtete Verhalten des $\mu^+$ wie folgt: \\
- Für 0.3 GeV deponiert das $\mu^+$ seine gesamte Energie im 20 cm langen Blei Block und zerfällt vollständig schwach in ein $\bar \nu_\mu + e^+ + \nu_e$.
- Für 1 GeV schlägt das $\mu^+$ ein $e^-$ aus seiner Schale in Form von Ionisierung mit einem elastischen Stoß, wobei dieses dann kurz darauf in Form von Bremsstrahlung $\gamma$'s emittieren. Auf dem Weg durch das Blei schlägt das $\mu^+$ einige $e^-$ raus, bevor es den Block verlässt. Auf seinem Weg werden mehrere $e^-$ ionisiert, wobei nur das erste genug Energie durch den elastischen Stoß bekam, um von der pmin Grenze als sekundäres Teilchen erfasst zu werden. 
- Für 10 GeV findet wieder Ionisation statt, wobei einige $\gamma$'s genug Energie besitzen, um Photoeffekt zu betreiben, wobei diese $e^-$ dann wieder Bremsstrahlung betreiben. Enigige wenige secondary $e^-$, die vom $\mu^+$ herausgeschlagen wurden, betreiben Bremsstrahlung mit genug Energie im $\gamma$ deponiert, sodass Pair Creation $\gamma \rightarrow e^-e^+$ passiert.
- Für 100 GeV finden die vorherigen Prozesse häufiger und energetischer statt, sodass auch deutlich häufiger pair creation über dem gegebenen threshold von $pmin = 0.01$ beobachtet werden kann. 
- Für 1 TeV werden aktiv Neutronen und Pb Kerne eine kinetische Energie zugeteilt bekommen, wobei es bei den Blei Kernen schwer zu sagen ist, ob diese auch aus dem Gitter geschlagen wurden. Dies ist durch $\gamma$'s passiert, die aus Bremsstrahlung hervor kommen. 

## Task b:
Die Energie des $\mu^+$ ist beim Verlassen des Copper sheets 0.998 GeV. Vor dem Sheet war die Energie 1.00557 GeV, also gilt $\Delta E \approx 7.57$ MeV. Für das Sheet mit Dicke $0.2$ cm ist $\frac{\Delta E}{\rho \Delta x} = 4.22$ $\frac{\text{MeV} \text{cm}^2}{\text{g}}$.

## Task c:
Für Eisen liegt der Energy loss bei $\Delta E \approx 6.97$ MeV.
Für Blei liegt der Energy loss bei $\Delta E \approx 7.561$ MeV. 
Wie in Task b gilt für ein sheet mit Dicke $0.2$ cm für Eisen $\frac{\Delta E}{\rho \Delta x} = 4.43$ $\frac{\text{MeV} \text{cm}^2}{\text{g}}$ und für Blei $\frac{\Delta E}{\rho \Delta x} = 3.33$ $\frac{\text{MeV} \text{cm}^2}{\text{g}}$

## Task d:
<figure align="center">
  <img src="geant4/Landau_Fit.png" alt="Landau Fit" width="60%">
</figure>

Bei durchqueren des Sheets werden secondary particles aus dem Gitter heraus geschlagen und dabei verlassen einige auch das Gitter. Durch das herausschlagen von Teilchen ist effektiv weniger Energie des $\mu$ im Sheet deposited, als das $\mu$ eigentlich verloren hat.  

## Task e:
<figure align="center">
  <img src="geant4/loss_betagamma_all.png" alt="Landau Fit_all" width="60%">
</figure>
<figure align="center">
  <img src="geant4/mean_dEdx_vs_betagamma.png" alt="Landau Fit_all" width="60%">
</figure>

Für $\beta\gamma = 0.1$ ist der $\mu$ Impuls zu gering um das Kupfer sheet sauber zu durchdringen. Der Landau fit beschreibt aber nur Teilchen mit einem Impuls hoch genug, um ein Material zu durchdringen; Genau genommen sogar am besten, wenn es genug Energie hat, sodass es vor und nach dem Sheet kaum Energieänderung stattgefunden hat. 