Tests and features missing:
------------------------------------------------------------
* problem when using joker resources:
--------------------------------------
You have placed on following hut: [wood,clay,gold]
available Resources: [wood,wood,joker,joker] 
do you want to buy this hut (y|n): [wood,clay,gold] ? (y) 
Traceback (most recent call last):
  File "./Game.py", line 109, in <module>
    main()
  File "./Game.py", line 100, in main
    game.processRound(round)
  File "./Game.py", line 55, in processRound
    boughtHuts = player.buyHuts(huts)
  File "/data/finn/python/python-proj/stoneage/Player.py", line 108, in buyHuts
    return self.strategy.buyHuts(self, huts)
  File "/data/finn/python/python-proj/stoneage/Strategy.py", line 252, in buyHuts
    return self.doBuyHuts(player, self.filterOutPayableHuts(player, huts), [])
  File "/data/finn/python/python-proj/stoneage/Strategy.py", line 261, in doBuyHuts
    self.buyHut(player, hut)
  File "/data/finn/python/python-proj/stoneage/Strategy.py", line 278, in buyHut
    player.buyHut(hut, hut.costs([]))
  File "/data/finn/python/python-proj/stoneage/Player.py", line 112, in buyHut
    self.removeResources(payment)
  File "/data/finn/python/python-proj/stoneage/Player.py", line 105, in removeResources
    self.joker.remove(resource)
ValueError: list.remove(x): x not in list
----------------------------------------------------------------------------
* use a dedicated class for the resource list!?
* implement payment for cards +

* ask for feeding with resources when possible
* ask for reaping order by cards and resources

* show cardpoints with multipliers and types +

* use '!' to show players score
* use '?' to show legend
* use abstract Baseclasses !?

