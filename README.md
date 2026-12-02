# Eldrazi-Sort
Magic The Gathering Digital Deck Tool

# How to use
Click [Console] then put in a valid console command

# Valid Commands

## Deck building commands

/cleardeck - clears your decklist. Do this before loading one.

/add - prompts you with a new text field to add a card to your decklist. The first card is always your commander put no commander as your first for standard

/save - downloads a encrypted txt which is your deck

/importdeck - upload your encrypted txt from /save to fill out your decklist 

##  /show

/show {target} - shows different things such as your decklist, life, command zone, hand, etc. valid targets:
decklist
deck
hand
graveyard
battlefield
exile

/hide {target} - hides anything shown with /show. Accepts all the same targets.

##  Move commands

/die {location} {target} - moves target from chosen location to graveyard. 
Valid locations:
deck
cmnd - command zone
hand
exil - exile
batl - battlefield
Valid targets -
Any number from 01 to 99 (needs to be double digit). (Ex /die hand 03 moves the 3rd card of your hand to your graveyard.
ra - random from location

/exi {location} {target} - /die but it exiles instead. Same targets
Valid locations:
Same as /die except exi is replaced with grv meaning graveyard.

/dep - same as /die and /exi except for battlefield and the same targets and stuff.

## Playing the game

/draw - moves the top card of your deck to your hand

/life {type} {value} - changed your life value.
Valid types:
add
sub - subtract
set
Valid values:
Any number from 00 to 99 (must be double digit)

# FAQ

Q: what is the name?
A: eldrazis are Eldritch horrors invented by wizards of the coast. I run an eldrazi deck so I thought that should be the name of the program.

Q: what is currently missing
A: partners, scrying, music, themes, better UI, local saves, tapping, moving cards to your hand

Q: what will be in the next version
A: at bare minimum: scrying, moving cards to your hand, and partners. Everything else is a goal for later.

Q: Where are the images?
A: This was originally meant to go in tandem with google slides decks. Probably will never have a card index or anything like that. Technically because of this you can use it for uno or something.
