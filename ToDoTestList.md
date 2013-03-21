Tests and features missing:
----------------------------------

-- some mysterious error in isPayable:

Traceback (most recent call last):
  File "./Game.py", line 78, in <module>
    main()
  File "./Game.py", line 69, in main
    game.processRound(round)
  File "./Game.py", line 37, in processRound
    player.placePersons(self.board)
  File "/home/finn/python/python-proj/stoneage/Player.py", line 72, in placePersons
    payableHut = self.fetchPayableHut(board.availableHuts())
  File "/home/finn/python/python-proj/stoneage/Player.py", line 41, in fetchPayableHut
    if self.isPayable(hut):
  File "/home/finn/python/python-proj/stoneage/Player.py", line 36, in isPayable
    usableResources.remove(resource)
ValueError: list.remove(x): x not in list

-- adding input possibilities
