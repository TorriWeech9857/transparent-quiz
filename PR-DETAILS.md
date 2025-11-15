## Overview

This PR introduces the `quiz-auction` smart contract, implementing an innovative auction engine for quiz participation on the Stacks blockchain. The contract handles bidding, settlement, quiz result verification, and reward distribution with a focus on transparency and fairness.

## Implementation Details

### Core Features

**Auction Lifecycle Management**
- Create auctions with configurable parameters (duration, minimum bid, participant slots)
- Time-locked bidding windows using block height constraints
- Automated settlement processes with winner determination
- Auction cancellation capabilities for organizers
- Active status tracking throughout auction lifecycle

**Bidding Mechanism**
- Transparent bid placement with minimum bid validation
- Slot-limited participation to control quiz size
- Duplicate bid prevention per participant
- Comprehensive bid tracking with timestamps
- Refund system for unsuccessful bidders after settlement

**Quiz Integration**
- Result submission by auction winners
- Cryptographic result hashing for integrity
- Score tracking and verification workflow
- Organizer-controlled result verification
- Complete audit trail of quiz performance

**Reward Distribution**
- Flexible reward allocation based on quiz performance
- Claim mechanism for winners to receive rewards
- Prize pool management from auction proceeds
- Platform fee collection system (configurable rate)
- Statistical tracking of bidder performance

**Access Control**
- Admin role for platform-wide management
- Organizer permissions for auction-specific operations
- Winner-only access to quiz submission
- Role-based verification and settlement controls

### Technical Specifications

**Data Structures:**
- 6 primary data maps for comprehensive state management
- Auction metadata with settlement tracking
- Bid records with refund status
- Winner positions and reward claims
- Quiz results with verification status
- Participant statistics and lifetime metrics

**Auction Parameters:**
- `quiz-id`: Identifier for associated quiz
- `start-height`: Block height when bidding opens
- `end-height`: Block height when bidding closes
- `min-bid`: Minimum bid amount required
- `max-slots`: Maximum number of participants
- Platform fee rate (default 5%, max 20%)

**State Transitions:**
1. Auction creation (inactive → pending)
2. Auction activation at start-height (pending → active)
3. Bidding phase (active with available slots)
4. Auction end at end-height (active → ended)
5. Settlement by organizer (ended → settled)
6. Quiz execution by winners
7. Result verification and reward allocation
8. Reward claiming by participants

### Function Categories

**Administrative (3 functions):**
- `set-admin` - Transfer admin privileges
- `set-platform-fee` - Configure platform fee percentage
- `withdraw-fees` - Collect accumulated platform fees

**Auction Management (2 functions):**
- `create-auction` - Initialize new quiz auction
- `cancel-auction` - Deactivate auction before settlement

**Bidding Operations (2 functions):**
- `place-bid` - Submit bid for auction participation
- `refund-bid` - Reclaim bid after losing auction

**Settlement (1 function):**
- `settle-auction` - Finalize auction and determine winners

**Quiz Operations (2 functions):**
- `submit-quiz-result` - Winners submit scores and proof
- `verify-quiz-result` - Organizers verify submitted results

**Rewards (2 functions):**
- `allocate-reward` - Assign rewards based on performance
- `claim-reward` - Winners claim allocated rewards

**Query Functions (10 functions):**
- Auction details, bids, winners, results, allocations
- Bidder statistics and lifetime metrics
- Admin info and platform configuration
- Status checks for auction state

## Security Considerations

- **Time-Lock Security**: Block-height-based timing prevents manipulation
- **Bid Escrow**: Funds held securely during auction period
- **Duplicate Prevention**: One bid per participant per auction
- **Role-Based Access**: Multi-tiered permission system
- **Refund Protection**: Guaranteed refunds for non-winners
- **Result Verification**: Two-step verification (submission + organizer approval)
- **Claim Prevention**: Single-claim enforcement with status tracking

## Contract Statistics

- **Lines of Code:** 418
- **Public Functions:** 12
- **Read-Only Functions:** 10
- **Private Functions:** 4
- **Data Maps:** 6
- **Error Codes:** 12

## Economic Model

**Platform Revenue:**
- Configurable platform fee (0-20%)
- Collected from prize pools
- Withdrawable by admin

**Prize Pool Formation:**
- Accumulated from winning bids
- Minus platform fee
- Distributed based on quiz performance

**Participant Economics:**
- Pay-to-play via auction bids
- Higher bids increase entry chances
- Rewards based on quiz scores, not bid amounts
- Non-winners receive full refunds

## Testing

The contract passes `clarinet check` validation successfully. Recommended test scenarios:
- Complete auction lifecycle (create → bid → settle → claim)
- Bid validation and slot limits
- Settlement with various winner configurations
- Quiz result submission and verification flow
- Reward allocation and claiming
- Refund mechanisms for losers
- Edge cases (duplicate bids, expired auctions, etc.)

## Use Cases

1. **Educational Quizzes** - Reward learning with tokenized prizes
2. **Trivia Competitions** - Host competitive knowledge contests
3. **Skill Assessments** - Verify and reward expertise
4. **Community Engagement** - Gamify participation
5. **Tournament Systems** - Multi-round competitive events

## Future Enhancements

- Dynamic prize pool distribution formulas
- Multi-token support for diverse reward types
- Batch auction creation for tournament brackets
- Integration with NFT-based participation tickets
- Automated winner selection algorithms
- Leaderboard and ranking systems
- Oracle integration for off-chain quiz data

## Files Changed

- `contracts/quiz-auction.clar` - New smart contract implementation
- `tests/quiz-auction.test.ts` - Test scaffolding
- `Clarinet.toml` - Contract configuration
