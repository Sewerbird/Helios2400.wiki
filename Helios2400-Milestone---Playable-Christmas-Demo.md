# Helios2400 Milestone - Playable Christmas Demo

I'd like to have a very basic prototype demo ready by Christmas Day with the following features:

- Two player Hotseat Gameplay
- One Planet Surface
- Rock-Paper-Scissors land army units
- Rudimentary army combat & city capturing
- Production out of cities
- King-Of-The-Hill Win Condition
- Able to Save/Load games & Scenarios

Each of these has a set of issues to be completed for their implementation.

## Hotseat Gameplay

The game will have two human players on the same machine, and so just needs a 'turn' mechanism to be built into the game.

- [ ] Implement Notion of 'Current Player'
- [ ] Implement Ownership
- [ ] Implement 'End Turn' Button

## Planet Surface

I'd like to have the movement of troops all wrapped up for basic overland travel. Movement should use up movement points that get replenished each turn.

- [ ] Restrict Army Movements to Land
- [ ] Implement Movement Budget for Units
- [ ] Display Move Path

## Design Basic Land Units

- [ ] Tank Army (Rock)
- [ ] Infantry Army (Paper)
- [ ] Artillery Army (Scissors)

## Rudimentary Army Combat & City Capture

- [ ] MoveTo onto Hostile Army causes Attack
- [ ] MoveTo onto Hostile City (with no Army on it) causes Capture
- [ ] Implement Army HP
- [ ] Implement Army Death

## City Army Production

- [ ] Make Dialog for a City to build Tank, Infantry, or Artillery
- [ ] Make City produce its current build each random # of turns
- [ ] Make Army appear in blank hex adjacent to City, otherwise Delay

## King-of-the-Hill Win Condition

- [ ] Cities track how many turns they've been controlled in a row by a player
- [ ] Cities marked 'Victory' trigger a WIN if held for 5 turns

## Save/Load Games

- [ ] Default Scenario is a saved game in a file with a '.scn' extension
- [ ] A Save game is a saved game in a file with a '.sav' extension
- [ ] Dialog for Saving/Loading Games
