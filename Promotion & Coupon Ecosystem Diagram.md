### Promotion & Coupon Ecosystem Diagram

```mermaid
flowchart TB
  subgraph Admin_Setup["Admin Setup"]
    Template[promotion_templates<br/>– reusable benefit rules]
    Promotion[promotions<br/>– campaign/program context]
    Coupon[coupons<br/>– manual entry codes]
  end

  subgraph Runtime_State["User-Specific State"]
    Wallet[user_promotions_wallet<br/>– benefits the user owns]
    Redemption[promotion_redemption<br/>– audit of each use]
  end

  Template -->|default rules| Promotion
  Promotion -->|base template| Template

  Coupon -->|inherits rules| Promotion
  Coupon -->|optional override| Template
  Coupon -->|inline rules| Coupon

  Coupon -->|manual claim| Wallet
  Promotion -->|automatic grant| Wallet
  Wallet -->|benefit applied| Redemption
  Coupon -->|manual redemption| Redemption
  Promotion -->|automatic redemption| Redemption

  Redemption -->|enforces limits| Wallet
  Coupon -. lifecycle rules .-> Coupon
  Wallet -. lifecycle rules .-> Wallet

  classDef node fill:#0f172a,stroke:#334155,color:#f8fafc;
  classDef process fill:#1e293b,stroke:#475569,color:#f8fafc;
  class Template,Promotion,Coupon,Wallet,Redemption node;
  class Admin_Setup,Runtime_State process;
```

**How to read it**
- Admin creates `promotion_templates`, wraps them in `promotions`, and issues optional `coupons`.
- Benefits surface to the user either automatically (`user_promotions_wallet`) or via coupon redemption.
- Every benefit application is captured in `promotion_redemption`, which feeds compliance, analytics, and limit checks.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Sequence Views

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant System
  participant User as New User
  participant Wallet as user_promotions_wallet
  participant Redemption as promotion_redemption

  Admin->>System: Create promotion_template ("$10 Bonus")
  Admin->>System: Create promotion ("NEW_USER_WELCOME_BONUS")<br/>linking template & schedule
  System-->>Admin: Promotion active

  User->>System: Completes onboarding trigger
  System->>Wallet: Insert benefit (promotionId, lifecycleRules, expiresAt)
  Note right of Wallet: Appears in “My Rewards”

  User->>System: Performs eligible transaction
  System->>Wallet: Validate benefit availability
  Wallet-->>System: Benefit details (rules, limits)
  System->>Redemption: Log redemption snapshot
  System-->>User: Apply bonus (e.g., credit $10)
  Redemption-->>Wallet: Increment redeemedCount / enforce limits
```

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant System
  participant Influencer
  participant Referee as New User
  participant WalletReferee as Referee Wallet
  participant Redeem as promotion_redemption
  participant ReferrerWallet as Referrer Wallet

  Admin->>System: Create promotion_template ("Influencer bonus")
  Admin->>System: Create promotion ("DASHAIN 2081 Influencer A")<br/>link template & metadata
  Admin->>System: Create coupon ("RONB81")<br/>link to promotion

  Influencer-->>Referee: Shares referral link with coupon code
  Referee->>System: Signs up via link<br/>providing code
  System->>System: Validate coupon (status, lifecycle)
  System->>WalletReferee: Grant benefit (couponId, promotionId, lifecycleRules)

  Referee->>System: Makes qualifying transaction
  System->>WalletReferee: Check availability & limits
  WalletReferee-->>System: Benefit details
  System->>Redeem: Log redemption (couponId, benefit values)
  Redeem-->>WalletReferee: Update redeemedCount / status

  Redeem->>System: Trigger referrer reward
  System->>ReferrerWallet: Grant benefit for referrer<br/>(promotionId, lifecycleRules)
  Note right of ReferrerWallet: Applies automatically on next transaction
```

------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Marketing Coupon (Manual Code Redemption)

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant System
  participant User
  participant Coupon as coupons
  participant Redemption as promotion_redemption

  Admin->>System: Create promotion_template ("Campaign fee waiver")
  Admin->>System: Create promotion ("SUMMER_CAMPAIGN_2025")<br/>link template, dates, metadata
  Admin->>System: Create coupon ("SUMMER25")<br/>links to promotion & lifecycle rules

  User->>System: Enters coupon code at checkout
  System->>Coupon: Validate code (status, maxRedeemCount, account scope)
  Coupon-->>System: Return benefit rules (via inline/template/promotion hierarchy)
  System->>System: Apply benefit to transaction (fee discount / bonus)
  System->>Redemption: Log redemption snapshot<br/>(couponId, promotionId, benefitApplied)
  Redemption-->>Coupon: Increment global & per-user counts
  System-->>User: Confirm discounted total
```

### CS / Compensation One-Off (Tracked)

```mermaid
sequenceDiagram
  autonumber
  participant CS as CS / Marketing
  participant System
  participant Coupon as coupons
  participant Wallet as user_promotions_wallet
  participant User
  participant Redemption as promotion_redemption

  CS->>System: Create ad-hoc coupon ("COMP-29481")<br/>personal availability, inline benefit_rules
  CS->>System: Grant benefit to user<br/>System inserts wallet entry linked to coupon

  User->>System: Starts next transaction
  System->>Wallet: Check available benefits for user
  Wallet-->>System: Return entry (couponId, inline rules, lifecycle status)
  System->>System: Apply compensation benefit automatically
  System->>Redemption: Log redemption (couponId, promotionId?, benefitApplied)
  Redemption-->>Wallet: Update redeemedCount / mark consumed
  System-->>User: Confirm compensation applied
```

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Milestone Trigger (Automatic Grant)

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant System
  participant Event as Milestone Event Engine
  participant Wallet as user_promotions_wallet
  participant User
  participant Redemption as promotion_redemption

  Admin->>System: Create promotion_template ("Tier upgrade bonus")
  Admin->>System: Create promotion ("MILESTONE_GOLD_TIER")<br/>link template, metadata, schedule

  User->>Event: Completes milestone (e.g., $5k lifetime volume)
  Event->>System: Emit qualifying event (userId, milestoneId)
  System->>Wallet: Insert wallet record<br/>(promotionId, lifecycleRules, expiresAt)
  Note right of Wallet: Visible in “My Rewards”

  User->>System: Executes next transaction
  System->>Wallet: Fetch available milestone benefit
  Wallet-->>System: Provide benefit rules & usage counters
  System->>System: Apply milestone benefit (e.g., fee waiver)
  System->>Redemption: Log redemption snapshot
  Redemption-->>Wallet: Update redeemedCount / mark expired if exhausted
```

### Loyalty Cycle (Recurring Reward with Cooldown)

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant System
  participant Scheduler
  participant Wallet as user_promotions_wallet
  participant User
  participant Redemption as promotion_redemption

  Admin->>System: Create promotion_template ("Monthly fee rebate")
  Admin->>System: Create promotion ("LOYALTY_MONTHLY_REWARD")<br/>includes cooldown rule

  Scheduler->>System: Monthly job selects eligible loyal users
  System->>Wallet: Upsert wallet entries<br/>(promotionId, lifecycleRules with cooldownPeriod)

  User->>System: Initiates transaction after grant
  System->>Wallet: Check benefit availability & cooldown compliance
  Wallet-->>System: Benefit details (redeemedCount, cooldown expiry)
  System->>System: Apply rebate if eligible
  System->>Redemption: Record redemption snapshot
  Redemption-->>Wallet: Increment redeemedCount and set cooldown timestamp
  System-->>User: Show discounted fee / bonus confirmation
```

Happy to draft more (e.g., loyalty tiers with stacked coupons, expiry reminders) if you keep the ideas coming.
