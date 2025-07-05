# Campaigns Documentation

## Overview

The 9Lives.so platform is built around **campaigns** - prediction markets where users can create and participate in decentralized betting on future outcomes. Each campaign represents a market with multiple possible outcomes that users can trade shares in.

## Campaign Architecture

### Core Components

```typescript
// Basic Campaign Structure
type Campaign = {
  identifier: `0x${string}`;           // Unique campaign ID
  poolAddress: `0x${string}`;          // AMM pool contract address
  name: string;                        // Campaign title
  description: string;                 // Campaign description
  picture: string | null;              // Campaign image
  outcomes: Outcome[];                 // Available outcomes to bet on
  settlement: SettlementType;          // How the campaign resolves
  starting: number;                    // Start timestamp
  ending: number;                      // End timestamp
  totalVolume: number;                 // Total trading volume
  creator: { address: string };        // Campaign creator
  winner: string | null;               // Winning outcome (after settlement)
  isYesNo: boolean;                    // True if binary Yes/No market
}
```

### Settlement Types

Campaigns can resolve through different mechanisms:

- **`ORACLE`** - External oracle provides the outcome
- **`POLL`** - Community voting determines the winner
- **`AI`** - AI resolver analyzes and determines outcome
- **`CONTRACT`** - Smart contract logic resolves automatically

### Market Types

#### AMM Markets (Automated Market Maker)
- Traditional prediction markets with liquidity pools
- Continuous trading with dynamic pricing
- Liquidity providers earn fees from trades

#### DPM Markets (Dynamic Pari-Mutuel)
- Pool-based betting where all bets go into shared pools
- Payouts determined by final pool ratios
- No continuous market making

## Campaign Lifecycle

### 1. Campaign Creation

```typescript
// Campaign Creation Process
const { mutateAsync: createCampaign } = useCreate();

const campaignData: CampaignInput = {
  name: "Will Bitcoin reach $100k by 2024?",
  desc: "Prediction about Bitcoin price milestone",
  picture: "https://...",
  starting: "2024-01-01T00:00:00Z",
  ending: "2024-12-31T23:59:59Z",
  outcomes: [
    { name: "Yes", seed: 50 },
    { name: "No", seed: 50 }
  ],
  seed: 100,                           // Total seed liquidity in USDC
  seedLiquidity: 100,
  settlementType: "ORACLE",
  oracleDescription: "Resolved using CoinGecko API"
};

await createCampaign(campaignData);
```

**Creation Requirements:**
- USDC balance for seed liquidity
- USDC allowance for contract
- Valid campaign parameters
- At least 2 outcomes

### 2. Trading Phase

Users can buy and sell shares in different outcomes:

```typescript
// Buying Shares
const { mutateAsync: buyShares } = useBuy();

await buyShares({
  campaignId: "0x...",
  outcomeId: "0x...",
  usdcAmount: 100,                     // Amount in USDC to spend
  minSharesOut: 90                     // Minimum shares expected (slippage protection)
});

// Selling Shares
const { mutateAsync: sellShares } = useSell();

await sellShares({
  campaignId: "0x...",
  outcomeId: "0x...",
  shareAmount: 50,                     // Shares to sell
  minUsdcOut: 45                       // Minimum USDC expected
});
```

### 3. Resolution Phase

Campaigns resolve through their specified settlement mechanism:

```typescript
// Oracle-based resolution
const { mutateAsync: resolveMarket } = useInfraMarket();

// Multi-stage resolution process
await resolveMarket({
  stage: "propose",
  campaignId: "0x...",
  winningOutcome: "0x..."
});
```

### 4. Claiming Rewards

Winners can claim their rewards after resolution:

```typescript
const { mutateAsync: claimRewards } = useClaim();

await claimRewards({
  campaignId: "0x...",
  outcomeId: "0x..."                   // Winning outcome
});
```

## Campaign Data Management

### Fetching Campaigns

```typescript
// List all campaigns with filtering
const { data: campaigns } = useCampaigns({
  category: "Crypto",
  orderBy: "volume",
  search: "bitcoin",
  createdBy: "0x..."
});

// Get featured campaigns
const { data: featured } = useFeaturedCampaigns();

// Get user's participated campaigns
const { data: participated } = useParticipatedCampaigns(userAddress);
```

### Real-time Data

```typescript
// Get current share prices
const { data: prices } = useSharePrices({
  campaignId: "0x...",
  outcomes: ["0x...", "0x..."]
});

// Calculate potential returns
const { data: returns } = usePotentialReturn({
  campaignId: "0x...",
  outcomeId: "0x...",
  investment: 100
});
```

## Position Management

### Tracking Positions

```typescript
// Current positions
const { data: positions } = usePositions(userAddress);

// Position history with P&L
const { data: history } = usePositionsHistory(userAddress);

// User activities
const { data: activities } = useActivities(userAddress);
```

### Position Structure

```typescript
type Position = {
  campaignId: string;
  campaignName: string;
  outcomeId: string;
  outcomeName: string;
  shares: number;                      // Current share balance
  invested: number;                    // Total USDC invested
  currentValue: number;                // Current position value
  unrealizedPnL: number;               // Profit/Loss
  isWinner: boolean;                   // If outcome won (resolved markets)
}
```

## Advanced Features

### Cross-Chain Trading

```typescript
// Buy shares using tokens from other chains
const { mutateAsync: buyWithZaps } = useBuyWithZaps();

await buyWithZaps({
  campaignId: "0x...",
  outcomeId: "0x...",
  fromChain: "ethereum",
  fromToken: "USDC",
  amount: 100
});
```

### Gasless Transactions

```typescript
// Buy shares without ETH for gas
const { mutateAsync: buyWithPaymaster } = useBuyWithPaymaster();

await buyWithPaymaster({
  campaignId: "0x...",
  outcomeId: "0x...",
  usdcAmount: 100
});
```

### Liquidity Provision

```typescript
// Add liquidity to earn fees
const { mutateAsync: addLiquidity } = useLiquidity();

await addLiquidity({
  campaignId: "0x...",
  usdcAmount: 1000
});

// View LP positions
const { data: lpPositions } = useUserLPs(userAddress);
```

## Market Mechanics

### AMM Pricing

AMM markets use constant product formulas:
- Prices adjust based on trading activity
- Higher demand increases price
- Arbitrage opportunities maintain efficiency

### DPM Mechanics

```typescript
// Calculate DPM probabilities
const { data: chances } = useDpmChances({
  campaignId: "0x...",
  outcomes: campaign.outcomes
});

// Returns probability distribution:
// { "0x...": 0.65, "0x...": 0.35 }
```

### Slippage Protection

All trades include slippage protection:
- **Buying**: 90% minimum share output
- **Selling**: 95% minimum USDC output
- **Customizable** slippage tolerance

## Error Handling

Common error scenarios:

```typescript
try {
  await buyShares(params);
} catch (error) {
  if (error.message.includes("Insufficient USDC")) {
    // Handle insufficient balance
  } else if (error.message.includes("Allowance")) {
    // Handle approval needed
  } else if (error.message.includes("Slippage")) {
    // Handle slippage exceeded
  }
}
```

## Best Practices

### Campaign Creation
1. **Clear descriptions** - Provide unambiguous outcome criteria
2. **Appropriate timing** - Allow sufficient trading time
3. **Seed liquidity** - Provide initial liquidity for better UX
4. **Oracle selection** - Choose reliable resolution mechanisms

### Trading
1. **Slippage awareness** - Monitor market depth before large trades
2. **Timing strategy** - Consider market timing and news events
3. **Risk management** - Diversify across multiple campaigns
4. **Exit planning** - Have clear profit-taking and stop-loss strategies

### Portfolio Management
1. **Regular monitoring** - Track positions and market movements
2. **Rebalancing** - Adjust positions based on new information
3. **Fee optimization** - Consider trading costs in strategy
4. **Claim timing** - Claim rewards promptly after resolution

## Integration Examples

### Campaign Dashboard Component

```typescript
function CampaignDashboard() {
  const { data: campaigns } = useCampaigns({ orderBy: "volume" });
  const { data: positions } = usePositions(userAddress);
  const { data: activities } = useActivities(userAddress);

  return (
    <div>
      <CampaignList campaigns={campaigns} />
      <PositionSummary positions={positions} />
      <ActivityFeed activities={activities} />
    </div>
  );
}
```

### Trading Interface

```typescript
function TradingInterface({ campaign }: { campaign: Campaign }) {
  const [selectedOutcome, setSelectedOutcome] = useState<string>();
  const [amount, setAmount] = useState<number>(0);
  
  const { mutateAsync: buy } = useBuy();
  const { data: returnEstimate } = useReturnValue({
    campaignId: campaign.identifier,
    outcomeId: selectedOutcome,
    usdcAmount: amount
  });

  const handleTrade = async () => {
    await buy({
      campaignId: campaign.identifier,
      outcomeId: selectedOutcome,
      usdcAmount: amount,
      minSharesOut: returnEstimate * 0.9 // 10% slippage tolerance
    });
  };

  return (
    <div>
      <OutcomeSelector 
        outcomes={campaign.outcomes}
        selected={selectedOutcome}
        onSelect={setSelectedOutcome}
      />
      <AmountInput value={amount} onChange={setAmount} />
      <EstimatedReturn estimate={returnEstimate} />
      <TradeButton onClick={handleTrade} />
    </div>
  );
}
```

## Monitoring and Analytics

### Key Metrics

- **Total Volume**: Sum of all trading activity
- **Active Campaigns**: Currently tradeable markets
- **User Participation**: Unique traders per campaign
- **Liquidity Depth**: Available liquidity for trades
- **Resolution Accuracy**: Oracle/AI performance tracking

### Performance Tracking

```typescript
// Track campaign performance
const campaignMetrics = {
  volume: campaign.totalVolume,
  participants: positions.length,
  liquidity: liquidityAmount,
  priceVolatility: calculateVolatility(priceHistory),
  resolutionTime: campaign.ending - campaign.starting
};
```

## Campaign Components Architecture

The campaign system is built with a modular component architecture that handles the complete user experience for prediction markets. Below is a detailed breakdown of all campaign-related components:

### Core Campaign Components

#### 1. CampaignItem
**File:** `/src/components/campaign/campaignItem.tsx`

Main container component for individual campaign cards.

```typescript
interface CampaignItemProps {
  data: Campaign;
}

// Key Features:
// - Manages selected outcome state
// - Handles navigation to campaign detail page
// - Toggles between campaign body and outcome selection views
// - Routing to `/campaign/{identifier}`
```

#### 2. CampaignBody
**File:** `/src/components/campaign/campaignBody.tsx`

Default view of campaign card showing all campaign information.

```typescript
interface CampaignBodyProps {
  data: Campaign;
  setSelectedOutcome: React.Dispatch<SelectedOutcome>;
}

// Composition:
// - CampaignItemHeader: Campaign title, image, progress
// - CampaignItemOutcomes: Outcome selection interface  
// - CampaignItemFooter: Volume and metadata display
```

#### 3. CampaignItemHeader
**File:** `/src/components/campaign/campaignItemHeader.tsx`

Displays campaign title, image, and progress indicators.

```typescript
interface CampaignItemHeaderProps {
  name: string;
  identifier: string;
  picture: string | null;
  solo?: boolean;
  soloRatio?: number;
}

// Features:
// - Campaign name and picture display
// - Solo campaign progress ring (SVG overlay)
// - Navigation link to campaign detail
```

#### 4. CampaignItemOutcomes
**File:** `/src/components/campaign/campaignItemOutcomes.tsx`

Adaptive outcome display based on campaign type and state.

```typescript
interface CampaignItemOutcomesProps {
  campaignId: string;
  outcomes: Outcome[];
  setSelectedOutcome: React.Dispatch<SelectedOutcome>;
  isYesNo: boolean;
  isConcluded: boolean;
}

// Behavior Patterns:
// - Concluded campaigns: "Claim rewards" button
// - Yes/No campaigns: Two-button layout with styled buttons
// - Multi-outcome campaigns: List format with predict buttons
```

#### 5. CampaignItemFooter
**File:** `/src/components/campaign/campaignItemFooter.tsx`

Shows campaign metadata and actions.

```typescript
interface CampaignItemFooterProps {
  data: Campaign;
}

// Features:
// - Total volume display (formatted USDC)
// - Watchlist button integration
// - Conditional volume display (only if > 0)
```

#### 6. SelectedOutcome
**File:** `/src/components/campaign/selectedOutcome.tsx`

Overlay component for outcome selection and deposit interface.

```typescript
interface SelectedOutcomeProps {
  campaignId: string;
  data: Outcome;
  selectedState: "buy" | "sell";
  setSelectedOutcome: React.Dispatch<SelectedOutcome>;
}

// Features:
// - Deposit amount input (number and range slider)
// - Analytics tracking for outcome selection
// - Close button to return to campaign body
// - Interactive deposit interface
```

### List and Container Components

#### 7. CampaignList
**File:** `/src/components/campaign/campaignList.tsx`

Main list component with comprehensive filtering and pagination.

```typescript
interface CampaignListProps {
  category?: string;
  orderBy: OrderBy;
  setOrderBy: React.Dispatch<OrderBy>;
  address?: string;
}

// Advanced Features:
// - Filtering: Sort by volume, newest, ending soon, ended recently
// - Search: Real-time search with 300ms debounce
// - Pagination: Infinite scroll with "Show More" button
// - Responsive grid: Adapts to degen mode settings
// - Error handling: Loading and error states
```

#### 8. FeaturedCampaigns
**File:** `/src/components/campaign/featuredCampaigns.tsx`

Displays curated featured campaigns.

```typescript
// Features:
// - Uses dedicated useFeaturedCampaigns hook
// - Same responsive grid layout as CampaignList
// - Error and loading state handling
// - Self-contained component (no props required)
```

#### 9. CampaignTabScene
**File:** `/src/components/campaign/campaignTabScene.tsx`

Main navigation component with tabbed interface.

```typescript
// Tab Structure:
// - Trending: Featured campaigns
// - Category tabs: Crypto, Sports, Politics, etc.
// - My Watchlist: User's saved campaigns

// Features:
// - Category selection and order-by filtering
// - Responsive design with horizontal scroll
// - State management for active tab and sort order
```

#### 10. UserCampaignsList
**File:** `/src/components/campaign/userCampaignsList.tsx`

Filtered campaign list for user-specific campaigns.

```typescript
// Features:
// - Uses active account address for filtering
// - Inherits all CampaignList functionality
// - User-specific campaign display
// - Connected to thirdweb account system
```

#### 11. WatchList
**File:** `/src/components/campaign/watchList.tsx`

Displays user's watchlisted campaigns.

```typescript
// Features:
// - Reads from userStore watchlist
// - Empty state handling ("No campaigns in watchlist")
// - Same grid layout as other list components
// - Real-time updates when watchlist changes
```

### Component Integration Patterns

#### Data Flow Architecture

```mermaid
graph TD
    A[CampaignTabScene] --> B[FeaturedCampaigns]
    A --> C[CampaignList]
    A --> D[WatchList]
    
    C --> E[CampaignItem]
    D --> E
    B --> E
    
    E --> F[CampaignBody]
    E --> G[SelectedOutcome]
    
    F --> H[CampaignItemHeader]
    F --> I[CampaignItemOutcomes]
    F --> J[CampaignItemFooter]
```

#### State Management Flow

```typescript
// Global State
const userStore = useUserStore(); // Watchlist management
const degenStore = useDegenStore(); // UI preferences

// Component State
const [selectedOutcome, setSelectedOutcome] = useState<SelectedOutcome>();
const [categoryIdx, setCategoryIdx] = useState(0);
const [orderBy, setOrderBy] = useState<OrderBy>("volume");

// Query State
const { data: campaigns } = useCampaigns({ category, orderBy, address });
const { data: featured } = useFeaturedCampaigns();
```

### UI/UX Patterns

#### Responsive Grid System

```css
/* Base grid pattern used across all list components */
.campaign-grid {
  @apply grid gap-2;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}

/* Responsive breakpoints */
@media (max-width: 768px) { /* 1 column */ }
@media (min-width: 769px) and (max-width: 1024px) { /* 2 columns */ }
@media (min-width: 1025px) { /* 3-4 columns based on degen mode */ }
```

#### Visual Design System

```typescript
// Card styling pattern
const cardStyles = "shadow-9card rounded border-2 border-black bg-white";

// Button patterns
const yesButton = "bg-9green text-white"; // Yes/True outcomes
const noButton = "bg-9red text-white";   // No/False outcomes
const neutralButton = "bg-9purple text-white"; // Other outcomes
```

#### Navigation Patterns

```typescript
// Campaign detail navigation
const navigateToCampaign = (campaignId: string, outcomeId?: string) => {
  const url = outcomeId 
    ? `/campaign/${campaignId}?outcomeId=${outcomeId}`
    : `/campaign/${campaignId}`;
  router.push(url);
};
```

### Performance Optimizations

#### Infinite Scroll Implementation

```typescript
const {
  data,
  fetchNextPage,
  hasNextPage,
  isFetchingNextPage
} = useCampaigns({ category, orderBy, address });

// Show more button for pagination
<Button 
  onClick={() => fetchNextPage()} 
  disabled={!hasNextPage || isFetchingNextPage}
>
  {isFetchingNextPage ? "Loading..." : "Show More"}
</Button>
```

#### Search Debouncing

```typescript
const [searchTerm, setSearchTerm] = useState("");
const debouncedSearch = useDebounce(searchTerm, 300);

// Search input with debounced queries
const { data: searchResults } = useCampaigns({ 
  search: debouncedSearch 
});
```

### Error Handling and Loading States

```typescript
// Component error boundaries
if (isLoading) return <CampaignSkeleton />;
if (error) return <ErrorMessage message={error.message} />;
if (!campaigns?.length) return <EmptyState message="No campaigns found" />;

// Graceful degradation for images
<Image 
  src={campaign.picture || "/default-campaign.png"}
  alt={campaign.name}
  onError={(e) => e.target.src = "/default-campaign.png"}
/>
```

### Analytics Integration

```typescript
// Outcome selection tracking
const trackOutcomeSelect = (campaignId: string, outcomeId: string) => {
  analytics.track("OUTCOME_SELECT", {
    campaignId,
    outcomeId,
    timestamp: Date.now()
  });
};
```

### Component Usage Examples

#### Basic Campaign Display

```typescript
function HomePage() {
  return (
    <div>
      <CampaignTabScene />
    </div>
  );
}
```

#### User Portfolio

```typescript
function UserPortfolio({ userAddress }: { userAddress: string }) {
  return (
    <div>
      <h2>My Campaigns</h2>
      <UserCampaignsList />
      
      <h2>My Watchlist</h2>
      <WatchList />
    </div>
  );
}
```

#### Custom Campaign List

```typescript
function CategoryPage({ category }: { category: string }) {
  const [orderBy, setOrderBy] = useState<OrderBy>("volume");
  
  return (
    <CampaignList 
      category={category}
      orderBy={orderBy}
      setOrderBy={setOrderBy}
    />
  );
}
```

This comprehensive component architecture provides a complete prediction market interface with sophisticated state management, responsive design, and seamless user interactions across all campaign-related features.

---

This documentation provides a comprehensive overview of the campaigns system, covering everything from basic concepts to advanced trading strategies and implementation details.