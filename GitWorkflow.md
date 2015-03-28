Svako ko ima commit pravo, može slobodno manje ispravke direktno da pusti u master granu i ostali će sa `git pull` moći da ih pokupe.

Za neke veće zakrpe može da se napravi posebna javna grana (git branch anikolic-itext-report; git push anikolic-itext-report origin) ili se radi u odvojenom klonu/grani, pa to objavi sa pull/merge request kroz GitHub ili zakrpom na grakic@debase.net koja je priređena sa `git format-patch`.

`git commit` bi trebalo koristiti nakon svake logički vezane ispravke, jer to kasnije pravi jedini changelog koji imamo. Pre objavljivanja (push) moguće je sa `git rebase -i` zbiti (squash) više predaja u jednu.

### Literatura
[Git documentation portal](http://git-scm.com/documentation)<br>
[Git community book](http://book.git-scm.com/)<br>
[Pro Git book](http://progit.org/book/)<br>
[Gitimmersion tutorial](http://gitimmersion.com/)<br>