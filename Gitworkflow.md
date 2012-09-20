Svako ko ima commit pravo, moze slobodno manje ispravke direktno da pusti u master granu i ostali ce sa git pull da ih pokupe.

Za neke vece zakrpe moze da se napravis posebna javna grana (git branch anikolic-itext-report; git push anikolic-itext-report origin) ili se radi u privatnom klonu/grani, pa na grakic@debase.net poslati merge request kroz Gitorious/patch sa git format-patch.

git commit bi trebalo da ide nakon svake logicki vezane ispravke, jer to kasnije pravi jedini changelog koji imamo. Pre objavljivanja (push) moguce je sa git rebase -i zbiti (squash) vise predaja u jednu.

### Literatura
[Git documentation portal](http://git-scm.com/documentation)
[Git community book](http://book.git-scm.com/)
[Pro Git book](http://progit.org/book/)
[Gitimmersion tutorial](http://gitimmersion.com/)