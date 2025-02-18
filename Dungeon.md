* game state
  * class (dictates rules)
    * warrior = 100hp, receives normal gold, inflicts 15 damage
    * thief   =  70hp, receives 1.2x gold, inflicts 10 damage
  * current HP = depends on class
  * current gold = 0gp
  * current room = (x,y)
* each rooms contains
  * bag o' gold
  * healing potion
  * monster
    * goblin    ( 6hp, 10dmg)
    * zombie    (12hp, 15dmg)
    * orc       (18hp, 20dmg)
    * sizemogre (55hp,  5dmg)
* objective = 100gp and don't reach 0 hp
* at start of game
  * enter dungeon size (>=1 both W and H) via cmd-line
    * default is 10 x 10
  * player selects class (W or T)
    * sets starting HP and loot multiplier
  * player is put into a corner (0,0), (0,H), (W,0), or (W,H)
  * dungeon rooms are randomly populated with
    * monster
    * loot (1..reasonable gp)
    * health (1..reasonable hp)
* each turn
  * move from current room (choose direction U, D, L, or R)
  * attack monster (if room contains monster and it's not dead)
    * monster always hits first
      * damage is random (0..max or 1..max?)
      * if hp <= 0 game over (dead)
    * player does MAX damage on every hit
    * according to sample monsters are not persistent
      * run away and the room become empty
      * also when you "run away" you don't leave the room; so it's more of a "give up and please don't hurt me" sort of run away 😖 
  * flee
    * monster gets 1 free hit
  * pick up gold (automatic)
    * current-gold += amount * loot-multiplier
    * if current-gold >= 100gp game over (win)
  * pick up healing potion 
    * only if hp < max-hp
    * potion remains if not picked up?
