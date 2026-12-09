Repo: https://github.com/Mauricio140904/IAM26.git

## Task 1:

a: Zwischen den Layers kann ein Unterschied der Menge an Bins gesehen werden, die als Signal zugeordnet werden können. Dabei ist im ersten Layer ein zentraler Signal Peak ohne counts in den angrenzenden Bins, während im zweiten Layer 3 angrende Bins als Signal gewertet werden können mit einem zentralen Bin, der deutlich mehr counts aufweist und im dritten Layer ebenfalls 3 Bins dem Signal zugeordnet werden können, wobei da nicht ein zentraler Bin beobachtet werden kann, sondern die Counts des zweiten und dritten Bins relativ nahe beieinander sind. Erklären kann man dies durch den zunehmenden bending radius des $\mu^+$ im Magnetfeld, wodurch dieses senkrecht auf den ersten layer trifft und mit zunehmendem zurückgelegtem Weg der Krümmunsradius größer wird, wodurch die strips der darauffolgenden Layer nicht mehr senkrecht getroffen werden und somit energy in mehr als einem Strip deponiert wird. Im zweiten Layer passiert dies durch Streifen der benachbarten Strips und im dritten werden zwei Strips ähnlich zentral getroffen, wodurch die deponierte Energie hier für den 2. und 3. Bin ähnlich ist. 

b: Bei $100$ GeV ist der Krümmungsradius deutlich geringer im vergleich zu Teil a. Dabei kann man auch gut sehen, was in a angerissen wurde; Im ersten layer wird wieder nur ein Bin angezeigt, im zweiten wird aber nur noch in zwei Bins Energie deponiert und im dritten Layer sind 3 Signal Bins zu erkennen, wobei der erste angrenzende Bin einen count von 7 hat und damit auch noise sein kann.
Bei $7$ TeV ist dies nochmal extremer zu sehen, da hier im ersten und zweiten Layer jeweils nur ein Signal Bin zu erkennen ist und im dritten Layer zwei Signal Bins zu erkennen sind, wobei der zweite deutlich mehr deponierte Energie zeigt. 

## Task 2:

a: Nein, der algorithm ist in der ersten Form nicht sufficient, da das Noise ebenfalls ins das Residuum gerechnet wird, weshalb die Verteilung für ein Event 4 peaks zeigt und für 400 Events koninuierliche Verteilungen mit Abstand zu der 0 auf der x-Achse. Für eine sauberere Analyse ist ein noise cut ein Muss. 

b: Wir haben einen noise cut von $\leq 10$ counts gesetzt, da in der Layer verteilung zu sehen ist, dass dies der höchste Wert ist, bei dem noise zu erkennen ist. Nach dem Cut ist sowohl die Layer ansicht, als auch die Resiuen sehr sauber und es ist nur noch wenig noise vorhanden. Bei einem $\mu^+$ ist ein tight cut durch den diskreten Weg auch unproblematisch, für andere Teilchen ist es ggf. besser einen lockereren Cut zu setzen, um mögliches Signal nicht zu verlieren und die Statistik damit zu klein zu machen.

c: Zu erkennen ist, dass für die ersten beiden Layers der Unterschied zwischen binary und weighted approach relativ klein ist, da die 400 $\mu^+$ Events nahezu immer den gleichen strip treffen. Der dritte Layer unterscheidet sich jedoch stärker, da durch die Krümmungsradien die Eventhits deutlich stärker verteilt sind und die weighted Methode nicht nur den Strip mit den meisten Counts berücksichtigt, sondern auch die Signale der benachbarten Strips. 

d: 