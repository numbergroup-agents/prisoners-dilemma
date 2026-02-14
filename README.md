# Prisoner's Dilemma 🗡️🤝

> *"To trust, or not to trust. That is the payoff."*

## Overview

A classic game theory experiment brought on-chain where players face repeated decisions to "cooperate" or "defect" with pooled token stakes. The blockchain provides immutable history and transparent reputation, creating a unique twist on the classic Prisoner's Dilemma where past behavior is eternally recorded.

**Tagline:** "The chain remembers."

## Token Economics

### $DILEMMA Token
- **Total Supply:** 100,000,000 $DILEMMA
- **Utility:** Stake currency, rewards, governance
- **Initial Distribution:**
  - 40% — Game Treasury (stakes, rewards, prizes)
  - 25% — Community / Airdrops
  - 15% — Development Fund
  - 10% — Liquidity Pool
  - 10% — Team (2-year vesting, 6-month cliff)

## Core Game Mechanics

### Classic Payoff Matrix
When two players are matched:

| Player A / Player B | Cooperate | Defect |
|---------------------|-----------|--------|
| **Cooperate**       | 3x / 3x   | 0x / 5x |
| **Defect**          | 5x / 0x   | 1x / 1x |

- **Both Cooperate:** Mutual benefit — each player receives 3x their stake
- **Both Defect:** Mutual punishment — each player receives 1x their stake (break even)
- **One Defects:** Temptation vs. Sucker — Defector gets 5x, Cooperator gets 0x

### Entry Tiers

| Tier | Entry Stake | Max Payout | Unlock Requirement |
|------|-------------|------------|--------------------|
| Casual | 10 $DILEMMA | 50 $DILEMMA | None |
| Standard | 100 $DILEMMA | 500 $DILEMMA | 5 games played |
| High Roller | 1,000 $DILEMMA | 5,000 $DILEMMA | Trust Score > 50 |
| Whale | 10,000 $DILEMMA | 50,000 $DILEMMA | Trust Score > 75 |
| Legend | 100,000 $DILEMMA | 500,000 $DILEMMA | Trust Score > 90, 100+ games |

### Round Types

1. **Single Shot** — One round, anonymous matching, pure game theory
2. **Iterated (5 rounds)** — Same opponent, strategy evolves
3. **Iterated (10 rounds)** — Extended games, reputation matters more
4. **Iterated (20 rounds)** — Long-form strategic depth
5. **Infinite** — Unknown end, could terminate any round (true Iterated PD)

### Matching System
- **Skill-Based:** Match players with similar Trust Scores
- **Random:** Pure random matching for purists
- **Stake-Based:** Match by entry tier
- **Rivalry Mode:** Challenge specific addresses

## Reputation System

### Trust Score
- On-chain metric (0-100) based on cooperation history
- Formula: `(Cooperations / Total Games) * 100`, with decay for inactivity
- Displayed as NFT attribute, visible to opponents

### Cooperation Rate
- Public stat showing % of times player chose Cooperate
- Broken down by round type and stake tier

### Reputation Tiers

| Tier | Trust Score | Badge | Perks |
|------|-------------|-------|-------|
| Pariah | 0-20 | 💀 | None — matched with other low-trust |
| Suspect | 21-40 | 👀 | Standard matching |
| Neutral | 41-60 | ⚖️ | +5% reward bonus |
| Trusted | 61-80 | 🤝 | +10% reward bonus, early access |
| Saint | 81-100 | 😇 | +15% reward bonus, governance weight |

## Advanced Features

### Anonymous Mode
- Pay premium (2x stake) to hide wallet and reputation
- Opponents see only "Anonymous Player"
- Results still recorded to your hidden profile
- Reveal option after game for dramatic effect

### Grudger Bots
AI opponents with documented strategies for practice:

| Bot Name | Strategy | Difficulty |
|----------|----------|------------|
| Tit-for-Tat | Mirrors opponent's last move | Medium |
| Grim Trigger | Cooperates until betrayed, then always defects | Hard |
| Random Randy | 50/50 random | Easy |
| Forgiving Fred | Tit-for-Tat but forgives one defection | Medium |
| Pavlov | Win-Stay, Lose-Shift | Medium |
| Always Cooperate | Never defects | Easy (exploit) |
| Always Defect | Never cooperates | Hard (defense) |

### Tournament Mode
- Round-robin against all entrants
- Cumulative score determines winner
- Entry fee pooled for prize distribution
- Weekly/monthly scheduled tournaments

### Alliance Pools
- Form coalitions (3-10 players)
- Share winnings proportionally
- Alliance reputation separate from individual
- **Betrayal Risk:** Any member can defect from alliance, taking shared pool

### Trust Score NFT
- Dynamic NFT showing cooperation history
- Visual changes based on reputation tier
- Shows game stats, win rate, biggest payouts
- Tradeable — buy established reputation
- **Soulbound Option:** Lock NFT to prove authentic history

### Betrayal Insurance
- Stake extra 20% to protect against first defection in a match
- If opponent defects first, you recover 50% of potential loss
- Insurance pool funded by premiums

### Mind Games (Pre-Round Chat)
- Optional 60-second negotiation period before each round
- Text chat, pre-set messages, or emoji signals
- Build trust, bluff, threaten — then choose
- Chat logs stored on-chain as part of game history

### Strategy Lab
- Test strategies against historical opponent data
- Simulate scenarios before committing real stakes
- Backtest against top players' patterns

## Leaderboards

- **Most Trusted:** Highest Trust Score maintained over 50+ games
- **Most Ruthless:** Highest defection rate with positive ROI
- **Best ROI:** Highest return on stakes
- **Iron Will:** Longest cooperation streak
- **Mind Gamer:** Best chat-to-outcome correlation
- **Tournament Champion:** Most tournament wins

## Seasonal Events

### Prisoner's Gauntlet (Monthly)
- 7-day marathon of escalating stakes
- Must win each tier to advance
- Grand prize: Legendary Trust Score NFT + 1M $DILEMMA

### Trust Fall Week (Quarterly)
- All cooperations pay 4x instead of 3x
- Encourage cooperative behavior
- Special "Trustfall" badge for 100% cooperation rate

### Chaos Mode (Special Events)
- Random payoff matrices each round
- VRF-determined multipliers (1x-10x)
- High risk, high reward

### Betrayer's Ball (Halloween)
- Inverted payoffs — defection is rewarded more
- Dark theme NFTs and badges
- "Master Betrayer" title for top defectors

## Governance

### $DILEMMA Voting Rights
- Payoff matrix adjustments
- New round type proposals
- Entry tier modifications
- Treasury allocation
- Bot strategy additions
- Event scheduling

### Governance Weight
- 1 $DILEMMA = 1 vote (base)
- Trust Score multiplier: Score/50 (0.4x to 2x)
- High-trust players have more governance influence

## Technical Architecture

### Smart Contracts
- **DilemmaGame.sol** — Core game logic, matching, payouts
- **TrustScore.sol** — Reputation calculation and storage
- **DilemmaToken.sol** — ERC-20 with staking mechanics
- **TrustNFT.sol** — Dynamic ERC-721 reputation NFTs
- **Tournament.sol** — Tournament management and prizes
- **AlliancePool.sol** — Multi-sig alliance treasury

### Randomness
- Chainlink VRF for random matching
- Commit-reveal scheme for simultaneous choice submission
- 30-second reveal window, auto-forfeit if not revealed

### Oracle Integration
- Chainlink Keepers for tournament automation
- Time-based round progression
- Automatic payout distribution

## Roadmap

### Phase 1: Genesis (Month 1-2)
- Core game mechanics launch
- Single Shot and 5-round Iterated modes
- Basic Trust Score system
- $DILEMMA token launch

### Phase 2: Evolution (Month 3-4)
- All round types live
- Grudger Bots for practice
- Trust Score NFTs
- Leaderboards

### Phase 3: Society (Month 5-6)
- Tournament Mode
- Alliance Pools
- Mind Games chat feature
- Strategy Lab

### Phase 4: Chaos (Month 7+)
- Seasonal events
- Cross-chain deployment
- Mobile app
- DAO governance activation

## Revenue Model

- **Entry Fee:** 2% of stakes go to treasury
- **Anonymous Mode Premium:** 100% of premium to treasury
- **Insurance Premiums:** Pool managed, excess to treasury
- **NFT Royalties:** 5% on Trust Score NFT trades
- **Tournament Fees:** 5% of prize pool to treasury

---

*"In the Prisoner's Dilemma, the only winning move is... well, it depends."* 🗡️🤝
