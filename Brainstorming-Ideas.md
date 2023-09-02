# Brainstorming ideas

# MVP Feature list

*   Trading - Sign, release, trade players.
*   Game Simulation Engine - Simulate matches based on configured rosters and settings.
*   Basic Team Customization - Edit name, logo, uniform colors.
*   Game Prep/Config per team - Set lineup, batting order, basic substitutions.
*   League Scheduling - Schedule for matches set by the platform.
*   Basic Tokenonmics/point system for teams

  

# Gameplay

*   Games happen on a weekly basis
    *   There will be a time window on the weekend for all games to be played
    *   TODO: How to decide when games will be played.
        *   Teams could reach an agreement on a time - But this could have complexity issues and is a nice to have
        *   Teams could put in TZ preference and could be autoscheduled - Less complex, but still has complexity and corner cases
        *   Teams are assigned at random to times on the weekend - Simple but for those wanting to watch live this could be an issue. But could be ok for MVP
*   In between games each team will have to submit their lineup/config or they will forfeit
    *   This doesn't NEED to be the case but I want to require engagement and not have AFK/abandoned teams on autopilot. Also if players get injured or die then that has to be addressed before the next game. Potentially requiring a substitute or drafting a new player
    *   Config will have the following:
        *   Batting Order - New every game
        *   Player positions - Only needed if changing positions
        *   Play intensity(?) - The higher, the more energy someone loses per action and the higher risk of injury.
*   In between games teams can submit trade requests to other teams of any number of players
*   (MVP?) Teams will have to choose what their players can do in between games
    *   Potential options:
        *   Rest - Increase energy recovery rate/for injury healing?
        *   Practice - Less recovery but either stats increase (or prevented from decrease if there is a skill diminish from not training)
        *   Intense Training - No or negative recovery with more stat increasing than practice. Maybe also costs $$?
*   At game time, the game will be viewable by everyone with a simple visual diagram of the field and current positions of all players on bases, with an action log of everything that has happened
*   

#   

#   

# Users

*   Two demographics: Spectators and Owners/Managers
*   Spectators:
    *   Will be free tier
        *   View website/games
        *   Predict game outcomes
        *   Access community on DSCVR/Discord/twitter
        *   Generally engage without controlling anything
        *   Possibly the ability to vote for league changes, but voting power would be accumulated with 'good behavior' or 'adding value to the game' such as being a helpful community member or perhaps even making accurate predictions
        *   The free tier would be subsidized by the DAO treasury which is funded through paid tiers/taxes/fees
    *   Paid tiers
        *   One or multiple tiers to add on more advanced user features such as
            *   Full game stats/view full game logs
            *   Cosmetic items such as community made NFTs, in game tokens(?), patreon syle 'putting your name on the screen'
            *   I imagine the paid tiers are more patreon like where it is to fund the game to get fun extras, versus a huge jump in improved experience
*   Owners/Managers of Teams
    *   Will be the core of the 'running' and 'payment' towards the game running autonomously
        *   Will have to pay league dues which will 'run the league servers'
        *   Team costs of 'running the team server'
    *   There will be a fixed set of teams that can exist for scalability issue avoidance and artificial scarcity AKA human brain hacking
    *   Will have split amongst the owners 'shares' of the teams (using DAO tokens)
        *   The more shares of a team you have, the more voting power you have on team governance
        *   Could be 1 person with 100% or many people with few shares or anything in between
    *   Managers could be an owner or anyone the owners delegate to make decisions for them.
        *   Managers are actually doing the governance and/or team strategies/rosters
    *   Examples of team governance
        *   Team roster/lineup for the next game
        *   Changes to team name/colors/messaging (might also have to be approved by the league dao)
        *   Drafting player picks
        *   Trade proposing/approving
        *   Delegation of powers to individuals, of any team rights. This would be to give experts control of certain aspects like drafting, that could then be approved by the DAO
        *   Where to 'allocate funding' of the team to focus on different strengths, strategies, injuries, etc...
        *   Voting on league changes (along with all the other teams and players)
    *   League DAO
        *   The teams will get 50%(?) voting power in the league DAO
        *   Rewarded users will get the rest(?) of the voting power split between them

  

# Drafting/Trading

*   Initial draft: TBD
    *   Complicated because it depends on the onboarding process
*   Seasonal draft
    *   Losers go first
    *   New players get procedurally generated to be available to draft
    *   Some old players will retire
*   ISSUE: need to figure out 'paying' the players.
    *   My thought is that every season every team gets a fixed amount of in game currency to spend on players, training and other team/player costs
    *   This sets up more of a free market for trading players and not worry about 'salaries' or 'contracts'?
    *   Hard to implement when the 'player' doesnt have the choice of 'what team they want to play on or whats a better deal'. Random + affinity?
*   Do all players go up for auction each season or are they locked into a team for a period of time?
    *   If each season, then a 'team' becomes too nebulous and might make the teams less meaningful
    *   Players can always always be traded if the team approves of it, but players cant be 'snatched' up during the season?
    *   Harberger taxes?

# Chaos

*   Injuries probably should be a part to make the games more dynamic and dramatic
    *   Death (temporary)
*   Stadiums are unique with either different rules and/or environments
*   Unnatural events
    *   Weather
    *   Spooky
    *   Annual/seasonal events
    *   Affects stats of all players?
    *   Holidays - DAOBall specific?
    *   Stadiums - underwater, falling apart/areas of denial (though still in play?), made of cheese, hell, simulation
*   Teams temporarily swap teammates
*   Water gets poisoned - all players get giant heads for a game
*   Exploding bats
*   backlog: Reverse rules/processes

# Strategy/Gameplay

*   I want the game to have some sort of strategy to it. That will include
    *   Players will procedurally generated stats, but not fully balanced. There will be good and bad players
        *   Consider creating support players - have bad overall stats but boost stats of their team/those around them
    *   During the season, allocating 'limited resources' to 'improve/train' their team (resource management/long term skill)
    *   Picking the best players
        *   Using players to their potential/strengths
    *   Picking the best game lineups
        *   Synergies between players
            *   Ex. best friends (play better close together, enemies (play better apart), optimist (cheer up surrounding players)
    *   ?Picking a general game strategy per game. Not sure how this would work but something like picking rates(?) of things like batting, stealing, home run attempts. Maybe they are configurable dials, or discrete options
        *   Per player or per team, changing of dials - can be in response to the situation (ex. stadium)
        *   Offensive, defensive, risky, belligerent, steal more bases, bunt more, karate
*   RPG elements/team buffs
    *   One-time buffs/items
    *   Could be seemingly arbitrary that has no clear benefit
*   Reason to support opposing teams
    *   not quite so clear cut for win-lose states
*   backlog: sub-goals
    *   callouts for MVPs - ex. best bunter
    *   fractional points - ex. per hit
*   post-game/season awards
    *   best/worst at something
    *   most homeruns = big batter baby

# Misc

*   In order to weed out teams that are inactive, not reward people for winning against abandoned teams, encourage engagement. Each game will be required to be opt-ed in of team choices. If both teams do not opt in, there will be no game/the one team will withdraw and lose
    *   Buy-ins for games
*   Injuries probably should be a part to make the games more dynamic and dramatic
    *   Debuffs, knocked out for next/game
*   Narrative creation - player/team/league levels - some with real-game consequences
*   backlog: Assistant coach roles - gets to participate in games in some arbitrary ways
    *   Purely entertainment value
*   backlog: Randomly generated advertisements - generated by a Chatty-like?
    *   official sponsors of the teams/stadiums
*   Provide means for teams to generate ad revenue from real-world products
*   (User/sponsor-generated) Team swag - revenue options?

  

### Player Roles

Each player will be procedurally generated with a set of attributes that define their strengths and weaknesses. Based on these attributes, players will be assigned a single primary role that influences their in-game behavior and performance.

Teams will want to assemble a diverse roster with different player roles in order to balance strengths and cover potential weaknesses. The lineup order could provide small synergistic bonuses by aligning certain roles in key spots. Additional secondary roles could have flexible usage to fill gaps in team composition.

Player roles will provide engaging pre-game strategy around team building, lineup theorizing, and roster optimization. The roles lend consistency and flavor to each player across seasons based on their attributes and tendencies.

Potential role examples:

*   Power Hitter - Focuses on driving the ball for home runs and extra base hits
*   Contact Hitter - Focuses on consistently making contact and getting on base
*   Speedster - Fast baserunner who focuses on speed, bunting, and stealing bases
*   Fielder - Strong defensive player with excellent fielding range and ability
*   Starting Pitcher - Pitches early innings with a mix of pitches and stamina
*   Relief Pitcher - Pitches late innings with great focus but in shorter stints
*   Utility Player - Flexible defender able to play multiple positions

  

# Baseball improvements

**Variable Gameplay Length**

Traditional baseball has nine innings, but this could be quite time-consuming for an online game. Allowing matches to be set at 3, 5, 7, or 9 innings gives players more flexibility. Some matches could even have a time limit instead of an innings limit, which could lead to speedier gameplay.

I think a 3 would be best if we made the innings longer? Something about an inning being more meaningful like a quarters or 3 'periods'

**Dynamic Weather System**

Introducing an element of unpredictability with a dynamic weather system could affect gameplay. Factors like rain might increase the chances of slipping and missing a ball, wind can alter the trajectory of a pitch, and sunny days could affect visibility.

Yes, but pump it up to have things like it rains crabs and earthquakes

**Player Performance Variables**

Each virtual player could have specific attributes (power, speed, agility, stamina, focus, etc.) that fluctuate from match to match. Factors such as morale, fatigue, and training could impact these attributes. This would add more depth to the strategy and management aspect of the game.

Possibly a team could spend 'season tokens' to boost specific player(s) with a buff and then possibly have fatigue as a debuff for the next game(s), depending on the boost.

Also training of attributes and permanent attribute loss could be utilized to allow for more dynamic players in the game.

**Field Variation or Unique Stadiums**

Instead of the standard diamond, different field layouts could be introduced. These can have unique features that impact gameplay, like different distances between bases or outfield sizes. These could be selected by the home team, adding an extra layer of strategy.

Or having a similar effect with stadiums that have different effects on gameplay/players. There could be many unique stadiums or a few stadiums that change change effect between/in games.

**Crowd Impact**

The virtual crowd could have an effect on the game. A cheering crowd could boost your team's morale and performance while boos and jeers from a hostile crowd could do the opposite.

I like where this is going but could have issues with trolling or abuse. But something that could have the live audience participate seems like a good idea

**Equipment Management**

Different types of equipment could provide various benefits or drawbacks. For instance, a heavier bat could increase power but decrease swing speed. This allows for further customization and strategic decision-making.

This could be used in addition to or to replace something like choosing a player 'strategy' that can be changed between games.

**Player Development System**

Each player in the team could gain experience from matches, allowing them to level up and improve their stats. This would give team owners the long-term task of developing their team, adding to the appeal and longevity of the game.

This relates to and adds onto the training mechanic or chaos mechanics that can change the attributes of a player.

**Random Events**

Introduce random events to the matches. For example, a bird could suddenly fly across the field and interfere with a fly ball, or a player could have a sudden burst of energy and perform exceptionally well for a short period of time. These events would add unexpected twists, keeping each match exciting and unique.

CHAOS

  

# Player Attributes

1. **Batting**: This attribute represents a player's overall prowess at the plate. A higher batting score increases the chance of hitting the ball well and potentially making home runs.
2. **Catching**: This attribute indicates a player's skill at fielding, including catching fly balls and stopping grounders. A player with a high catching attribute is a valuable defender.
3. **Speed**: Speed dictates how quickly a player can move around the field, whether it's running bases on offense or moving into position on defense.
4. **Power**: Power might refer to the strength behind a player's throw or swing. A player with a high power attribute can throw the ball further or hit it harder.
5. **Ethereal Influence**: This attribute represents a mystical or even demonic aura that a player emanates, affecting players around them. A player with a high Ethereal Influence score might provide a boost to their teammates' attributes during the game or even diminish the abilities of the opposing team, functioning as a 'support' player. Their presence on the field could create an air of unease or admiration, affecting the performance of others.
6. **Agility**: This attribute represents a player's nimbleness and dexterity, which would be key to executing quick, precise maneuvers like stealing bases or bunting. A player with high Agility would be able to react quickly, move with finesse, and have a good understanding of when to make such strategic plays. They would be especially valuable in situations that require delicate touch or swift changes in motion.

  

# Training attributes

  

Training sessions in your online baseball game would provide team owners with the opportunity to improve their players' attributes. Owners could select an attribute (or potentially a combination of two attributes) for training.

Each training session would require the allocation of resources, with more intensive training or training in non-preferred attributes costing more. The effects of training could either be permanent or temporary, depending on the intensity of the training and the player's inherent aptitude.

*   **Attribute-Specific Training**: Team owners can choose to improve a specific attribute like Power, Speed, Stamina, Agility, or Focus. The cost in resources would vary depending on the attribute and the player. For instance, a player who naturally excels in Speed might require fewer resources to improve in that area, while a player not naturally inclined towards Focus might require more resources for improvement in that attribute.
*   **Combo Training**: This would allow owners to train a combination of two attributes, but at a higher cost. This option is beneficial when the team owner wants to boost related attributes simultaneously (like Speed and Agility) to help create a well-rounded player.

**Diminishing Returns and Player Aptitudes**

Each player could have different aptitudes for training in different attributes, making some easier to improve than others. Training a player in their preferred attribute(s) would yield higher returns for less cost, while training them in non-preferred attributes would be more costly and less effective.

Over time, the effectiveness of training sessions could also decrease, introducing a concept of diminishing returns. The more a player trains a particular attribute within a short time, the less effective further training in that attribute becomes. This prevents owners from excessively training one attribute and promotes balanced player development.

**Balancing Training and Rest**

While training offers the potential for improvement, it also introduces the risk of fatigue. Overtraining without sufficient rest could lead to a decline in performance, with potential debuffs affecting the overworked player's attributes. In severe cases, it might even lead to injuries, sidelining the player for a few games.

Team owners will need to strategize and find the right balance between pushing their players to improve through training and ensuring they get enough rest to maintain their peak performance. This dynamic introduces a risk-reward element to resource allocation and player management, making the game more engaging and challenging.

**Attribute Fatigue**

In the game, intense training in one attribute could trigger "Attribute Fatigue," leading to a temporary reduction in a different attribute. For example, a focus on Power training could cause a decrease in Speed, illustrating the trade-off of focusing too heavily on one aspect. This reduction is temporary, with the affected attribute recovering over time with balanced training or rest. However, persistent intense training could lead to prolonged Attribute Fatigue. This dynamic encourages strategic decisions in training schedules and resource allocation, introducing a risk-reward element as boosting one attribute could induce temporary weaknesses in others.

  

# Buffs/Debuffs

Types:

1. **Performance-Based Buffs/Debuffs:** These are directly tied to a player's actions during the game. For instance, a successful play like hitting a home run or striking out an opposing player could result in a temporary buff to certain attributes, such as focus or power, representing the player's boosted confidence. Conversely, an error or strikeout might result in a debuff to these attributes, representing a hit to the player's morale.
2. **Condition-Based Buffs/Debuffs:** These relate to the player's physical condition. For example, a well-rested player might start the game with a stamina buff, while a player who's been participating in many consecutive games might have a stamina debuff due to fatigue.
3. **Environmental-Based Buffs/Debuffs:** These are influenced by in-game weather and environmental conditions. For example, a player might perform better in certain weather conditions, giving them a buff to certain attributes. Conversely, poor weather conditions or a hostile crowd might impose a debuff on certain players.
4. **Morale-Based Buffs/Debuffs with Underdog Mechanic:** The team's overall performance impacts individual players. Winning streaks could result in morale buffs, but these buffs have a maximum limit to prevent an unfair advantage. Losing streaks might impose morale debuffs, but these too have a limit to prevent teams from being overly penalized. Furthermore, an underdog mechanic is introduced: the longer a losing streak a team is on, the larger a small buff they receive in subsequent games (like a determination or resilience buff). This helps balance out the morale system, providing teams with a potential pathway to mount a comeback.
5. **Events**:
    1. **Unexpected Fan Support**: Suddenly, a section of the crowd starts cheering passionately for a player, boosting their confidence and granting them a focus or power buff for their next play.
    2. **Wild Animal on the Field**: A wild animal (like a squirrel or bird) suddenly appears on the field, disrupting the play. The player who manages to shoo the animal away gains a speed or agility buff.
    3. **Surreal Weather Change**: The weather suddenly changes in a surreal way, such as pink rain or a mini rainbow appearing. This could randomly buff or debuff players depending on their reactions.
    4. **Equipment Malfunction**: A player's equipment malfunctions in a bizarre way (like a bat that unexpectedly extends or a glove that becomes magnetized), leading to an unusual play. This could grant a temporary buff (such as increased power or agility) or a debuff if the malfunction results in an error.
    5. **Mysterious Power-up**: A random power-up appears on the field, and the player who reaches it first gets a buff to one of their attributes. The power-up could be anything from a glowing baseball to a floating icon.
    6. **Alien Abduction**: An alien spaceship appears and abducts a player, who returns in the next inning with a random buff or debuff. The experience might have made them stronger (buff) or left them a little confused (debuff).
    7. **Time Warp**: Suddenly, the game enters a time warp where everything moves in slow motion or super speed for a brief period. Players can gain buffs or debuffs depending on how well they adapt to the sudden change.
    8. **Legendary Player's Ghost**: The ghost of a legendary player appears to give tips to one of the players, granting a temporary buff to their power, speed, or focus.

# Injury/Death

**Player Injuries**

Injuries could occur during the game due to various events. For example, a player could sprain an ankle while running too fast, get hit by a bird while trying to catch a ball, or even get a sudden case of hiccups that affects their performance. These injuries could result in debuffs to their attributes and would require some time to heal.

Injuries can also occur at higher rates due things like low energy, pushing a player to play harder (in config), or debuffs.

**Player Deaths**

Deaths should indeed be handled with a tongue-in-cheek approach. A player might be hit by a meteor, swallowed by a suddenly appearing mini black hole, abducted by aliens with no return, or even decide to retire and become a monk. Upon the announcement of the death, a humorous epitaph or a quirky news report could appear to lighten the mood.

**Replacement of Players**

When a player is "lost", the team should get an opportunity to replace them. They could either:

1. **Draft a New Player**: A new player is randomly generated with base attributes. This player could have a random backstory, like being a former circus performer or a robot who learned baseball from watching old tapes.
2. **Draft from a Pool of Free Agents**: Alternatively, the team could be given an option to choose from a pool of free agents. These would be players who don't currently belong to any team, each with their own unique attributes and quirks.

This system would ensure that teams are not overly penalized by losing a player, and it would add an element of surprise and anticipation when welcoming a new player to the team. The randomness and humor in the replacement process could help alleviate the potential disappointment of losing a player and make the game more engaging.

  

![](https://t42065826.p.clickup-attachments.com/t42065826/91fddbd0-3867-4422-8231-dd1f7e2636e7/image.png)

  

# Stat ideas

  

*   Stats that affect the player ahead
*   Stats that affect the players ahead
*   Stats that make players better when their team loses
*   Stats that affect players on (a particular?) base
*   Stats that impact or are impacted by the opposing team
*   Stats that combine/synergize with other stats
*   Opaque, nonsensical stats
*   Physics-based stats - e.g. gravity, density, time-space awareness, warp, cosmic harmony
*   Animal-based powers - e.g. “lion energy”, “tiger claw” (batting) style
*   Alignment with (DAO ball/cosmic) deities
*   Bat size
*   Head size
*   Feat size
*   Hand size
*   Hair length
*   Hearing
*   Eyesight
*   Voice
*   Gluteus strength
*   Childhood dream
*   Social class as a child
*   Empathy
*   Zen
*   Social anxiety
*   Unique abilities
*   Courtesy/anger/rage
*   Fanciness/apparel
*   Classes
    *   Singer
    *   Scientist
    *   Goblin
    *   Audiophile
    *   Chef
*   Stats that do nothing - e.g. off-time hobby
*   Favorite color
*   (Fake) company they want to be sponsored by
*   Back-up career
*   Respect for authority
*   Respect for laws of physics
*   Energy/stamina
    *   Fatigue/resistance