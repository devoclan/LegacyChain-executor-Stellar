LegacyChain Executor-Stellar

> A "Dead Man's Switch" inheritance system built on Stellar blockchain using Soroban smart contracts

 Overview

LegacyChain Executor-Stellar enables automatic distribution of Stellar assets (XLM and tokens) to pre-defined beneficiaries if a user fails to check in for 1 year. This moves away from active DeFi trading into passive, long-term asset management and estate planning on the blockchain.

 Repositories

This project is split across three repositories, one per component:

- [legacychain-executor-stellar-contract](https://github.com/jhayniffy/legacychain-executor-stellar-contract) — Soroban smart contracts (Rust)
- [legacychain-executor-stellar-backend](https://github.com/jhayniffy/legacychain-executor-stellar-backend) — API service (Node.js/Express/TypeScript)
- [legacychain-executor-stellar-frontend](https://github.com/jhayniffy/legacychain-executor-stellar-frontend) — Web app (React/Vite/TypeScript)

This repository remains the entry point for architecture, high-level docs, and links to each component. See each linked repo's README for setup instructions specific to that component.

Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                          │
│                    (React + Stellar Wallet)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ HTTPS/REST API
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                       BACKEND SERVICE                           │
│                    (Node.js/Express API)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Monitoring  │  │ Notification │  │   Database   │         │
│  │   Service    │  │   Service    │  │  (PostgreSQL)│         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ Stellar SDK
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    STELLAR BLOCKCHAIN                           │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              SOROBAN SMART CONTRACTS                     │  │
│  │                                                          │  │
│  │  ┌────────────────┐      ┌────────────────┐            │  │
│  │  │ Inheritance    │      │  Asset Manager │            │  │
│  │  │ Plan Contract  │◄────►│   Contract     │            │  │
│  │  └────────────────┘      └────────────────┘            │  │
│  │         │                         │                     │  │
│  │         │                         │                     │  │
│  │         ▼                         ▼                     │  │
│  │  ┌─────────────────────────────────────┐               │  │
│  │  │    Stellar Asset Custody            │               │  │
│  │  │    (XLM + Stellar Tokens)           │               │  │
│  │  └─────────────────────────────────────┘               │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

 Project Structure

> As of the split into separate repositories, `contract/`, `backend/`, and `frontend/` below each live in their own repo (linked in [Repositories](#repositories)) rather than as subfolders here. The structure is kept for reference.

```
legacychain-executor-stellar/
├── contract/                      # Soroban Smart Contracts
│   ├── src/
│   │   ├── lib.rs                # Main contract entry point
│   │   ├── inheritance_plan.rs   # Inheritance plan logic
│   │   ├── asset_manager.rs      # Asset custody and distribution
│   │   ├── types.rs              # Contract data types
│   │   └── errors.rs             # Error definitions
│   ├── tests/
│   │   ├── integration_tests.rs  # Full lifecycle tests
│   │   └── property_tests.rs     # Property-based tests
│   ├── Cargo.toml
│   └── README.md
│
├── backend/                       # Backend API Service
│   ├── src/
│   │   ├── index.ts              # Express app entry point
│   │   ├── routes/
│   │   │   ├── plans.ts          # Inheritance plan endpoints
│   │   │   ├── checkin.ts        # Check-in endpoints
│   │   │   └── notifications.ts  # Notification endpoints
│   │   ├── services/
│   │   │   ├── stellar.service.ts    # Stellar SDK integration
│   │   │   ├── monitoring.service.ts # Deadline monitoring
│   │   │   └── notification.service.ts # Email/alerts
│   │   ├── models/
│   │   │   ├── plan.model.ts     # Database models
│   │   │   └── user.model.ts
│   │   └── config/
│   │       ├── database.ts       # DB configuration
│   │       └── stellar.ts        # Stellar network config
│   ├── migrations/               # Database migrations
│   ├── package.json
│   ├── tsconfig.json
│   ├── .env.example
│   └── README.md
│
├── frontend/                      # React Frontend
│   ├── src/
│   │   ├── App.tsx               # Main app component
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx     # User dashboard
│   │   │   ├── CreatePlan.tsx    # Plan creation form
│   │   │   ├── ManageBeneficiaries.tsx
│   │   │   └── CheckIn.tsx       # Check-in interface
│   │   ├── components/
│   │   │   ├── WalletConnect.tsx # Stellar wallet integration
│   │   │   ├── AssetBalance.tsx  # Asset display
│   │   │   ├── Timeline.tsx      # Check-in timeline
│   │   │   └── BeneficiaryList.tsx
│   │   ├── services/
│   │   │   ├── api.service.ts    # Backend API client
│   │   │   └── stellar.service.ts # Stellar wallet integration
│   │   ├── hooks/
│   │   │   ├── useStellarWallet.ts
│   │   │   └── useInheritancePlan.ts
│   │   └── utils/
│   │       └── stellar.utils.ts
│   ├── package.json
│   ├── vite.config.ts
│   ├── .env.example
│   └── README.md
│
├── docs/                          # Documentation
│   ├── API.md                    # API documentation
│   ├── DEPLOYMENT.md             # Deployment guide
│   └── ARCHITECTURE.md           # Detailed architecture
│
├── .gitignore
├── LICENSE
└── README.md
```

Technology Stack

Smart Contracts
- **Language**: Rust
- **Platform**: Soroban (Stellar Smart Contracts)
- **SDK**: `soroban-sdk`
- **Testing**: `soroban-sdk::testutils`, `proptest`

Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: PostgreSQL
- **Stellar SDK**: `@stellar/stellar-sdk`
- **Scheduler**: `node-cron`
- **Email**: `nodemailer`

 Frontend
- **Framework**: React 18+
- **Build Tool**: Vite
- **Language**: TypeScript
- **Wallet Integration**: Freighter, Albedo
- **UI Library**: Tailwind CSS
- **State Management**: React Context + Hooks

  Code Snippets

  1. Smart Contract - Inheritance Plan (Rust/Soroban)

```rust
#![no_std]
use soroban_sdk::{contract, contractimpl, contracttype, Address, Env, Vec, token};

#[contracttype]
pub struct Beneficiary {
    pub address: Address,
    pub allocation_percentage: u32, // Basis points (10000 = 100%)
}

#[contracttype]
pub struct InheritancePlan {
    pub owner: Address,
    pub beneficiaries: Vec<Beneficiary>,
    pub deadline: u64, // Unix timestamp
    pub inactivity_period: u64, // Seconds (1 year = 31536000)
    pub is_distributed: bool,
}

#[contract]
pub struct InheritanceContract;

#[contractimpl]
impl InheritanceContract {
    /// Create a new inheritance plan
    pub fn create_plan(
        env: Env,
        owner: Address,
        beneficiaries: Vec<Beneficiary>,
        inactivity_period: u64,
    ) -> Result<(), Error> {
        owner.require_auth();
        
        // Validate allocations sum to 100%
        let total: u32 = beneficiaries.iter().map(|b| b.allocation_percentage).sum();
        if total != 10000 {
            return Err(Error::InvalidAllocation);
        }

        let deadline = env.ledger().timestamp() + inactivity_period;
        
        let plan = InheritancePlan {
            owner: owner.clone(),
            beneficiaries,
            deadline,
            inactivity_period,
            is_distributed: false,
        };

        env.storage().instance().set(&owner, &plan);
        
        env.events().publish(("plan_created", owner), deadline);
        Ok(())
    }

    /// User check-in to reset deadline
    pub fn check_in(env: Env, owner: Address) -> Result<u64, Error> {
        owner.require_auth();

        let mut plan: InheritancePlan = env.storage()
            .instance()
            .get(&owner)
            .ok_or(Error::PlanNotFound)?;

        if plan.is_distributed {
            return Err(Error::AlreadyDistributed);
        }

        // Reset deadline
        let new_deadline = env.ledger().timestamp() + plan.inactivity_period;
        plan.deadline = new_deadline;
        
        env.storage().instance().set(&owner, &plan);
        env.events().publish(("check_in", owner), new_deadline);
        
        Ok(new_deadline)
    }

    /// Distribute assets to beneficiaries
    pub fn distribute(env: Env, owner: Address, token_address: Address) -> Result<(), Error> {
        let mut plan: InheritancePlan = env.storage()
            .instance()
            .get(&owner)
            .ok_or(Error::PlanNotFound)?;

        // Check deadline has passed
        if env.ledger().timestamp() < plan.deadline {
            return Err(Error::DeadlineNotReached);
        }

        if plan.is_distributed {
            return Err(Error::AlreadyDistributed);
        }

        let token_client = token::Client::new(&env, &token_address);
        let contract_address = env.current_contract_address();
        let total_balance = token_client.balance(&contract_address);

        // Distribute to each beneficiary
        for beneficiary in plan.beneficiaries.iter() {
            let amount = (total_balance * beneficiary.allocation_percentage as i128) / 10000;
            token_client.transfer(&contract_address, &beneficiary.address, &amount);
        }

        plan.is_distributed = true;
        env.storage().instance().set(&owner, &plan);
        
        env.events().publish(("distributed", owner), total_balance);
        Ok(())
    }

    /// Emergency override - withdraw all assets
    pub fn emergency_override(env: Env, owner: Address, token_address: Address) -> Result<(), Error> {
        owner.require_auth();

        let mut plan: InheritancePlan = env.storage()
            .instance()
            .get(&owner)
            .ok_or(Error::PlanNotFound)?;

        if plan.is_distributed {
            return Err(Error::AlreadyDistributed);
        }

        let token_client = token::Client::new(&env, &token_address);
        let contract_address = env.current_contract_address();
        let balance = token_client.balance(&contract_address);

        // Transfer all assets back to owner
        token_client.transfer(&contract_address, &owner, &balance);

        plan.is_distributed = true;
        env.storage().instance().set(&owner, &plan);
        
        env.events().publish(("emergency_override", owner), balance);
        Ok(())
    }
}

#[contracttype]
pub enum Error {
    InvalidAllocation = 1,
    PlanNotFound = 2,
    DeadlineNotReached = 3,
    AlreadyDistributed = 4,
    Unauthorized = 5,
}
```

 2. Backend - Monitoring Service (TypeScript)

```typescript
// backend/src/services/monitoring.service.ts
import cron from 'node-cron';
import { StellarService } from './stellar.service';
import { NotificationService } from './notification.service';
import { PlanModel } from '../models/plan.model';

export class MonitoringService {
  private stellarService: StellarService;
  private notificationService: NotificationService;

  constructor() {
    this.stellarService = new StellarService();
    this.notificationService = new NotificationService();
  }

  /**
   * Start monitoring job - runs every 24 hours
   */
  startMonitoring(): void {
    // Run every day at 00:00
    cron.schedule('0 0 * * *', async () => {
      console.log('Running deadline monitoring job...');
      await this.checkAllDeadlines();
    });

    console.log('Monitoring service started');
  }

  /**
   * Check all active inheritance plans
   */
  private async checkAllDeadlines(): Promise<void> {
    try {
      const activePlans = await PlanModel.findAll({
        where: { is_distributed: false }
      });

      for (const plan of activePlans) {
        await this.checkPlanDeadline(plan);
      }
    } catch (error) {
      console.error('Error checking deadlines:', error);
    }
  }

  /**
   * Check individual plan deadline and send notifications
   */
  private async checkPlanDeadline(plan: any): Promise<void> {
    const now = Date.now();
    const deadline = new Date(plan.deadline).getTime();
    const daysUntilDeadline = Math.floor((deadline - now) / (1000 * 60 * 60 * 24));

    // Send notifications at specific intervals
    const notificationDays = [90, 30, 7, 1];
    
    if (notificationDays.includes(daysUntilDeadline)) {
      await this.notificationService.sendDeadlineWarning(
        plan.user_email,
        plan.owner_address,
        daysUntilDeadline
      );
    }

    // Check if deadline has passed
    if (now >= deadline) {
      await this.handleDeadlineExpired(plan);
    }
  }

  /**
   * Handle expired deadline
   */
  private async handleDeadlineExpired(plan: any): Promise<void> {
    console.log(`Deadline expired for plan: ${plan.owner_address}`);
    
    // Mark as eligible for distribution
    await PlanModel.update(
      { status: 'EXPIRED' },
      { where: { id: plan.id } }
    );

    // Notify user and beneficiaries
    await this.notificationService.sendDeadlineExpiredNotification(
      plan.user_email,
      plan.owner_address
    );

    // Log for audit
    console.log(`Plan ${plan.owner_address} marked as expired`);
  }

  /**
   * Get plan status from blockchain
   */
  async getPlanStatus(ownerAddress: string): Promise<any> {
    return await this.stellarService.getInheritancePlan(ownerAddress);
  }
}
```

 3. Frontend - Dashboard Component (React/TypeScript)

```typescript
// frontend/src/pages/Dashboard.tsx
import React, { useEffect, useState } from 'react';
import { useStellarWallet } from '../hooks/useStellarWallet';
import { useInheritancePlan } from '../hooks/useInheritancePlan';
import { AssetBalance } from '../components/AssetBalance';
import { Timeline } from '../components/Timeline';
import { BeneficiaryList } from '../components/BeneficiaryList';

interface InheritancePlan {
  owner: string;
  deadline: number;
  beneficiaries: Array<{
    address: string;
    allocation_percentage: number;
  }>;
  is_distributed: boolean;
  assets: Array<{
    type: string;
    balance: string;
  }>;
}

export const Dashboard: React.FC = () => {
  const { publicKey, connected, connect } = useStellarWallet();
  const { plan, loading, checkIn, refreshPlan } = useInheritancePlan(publicKey);
  const [timeRemaining, setTimeRemaining] = useState<string>('');

  useEffect(() => {
    if (plan?.deadline) {
      const interval = setInterval(() => {
        const now = Date.now();
        const deadline = plan.deadline * 1000;
        const diff = deadline - now;

        if (diff <= 0) {
          setTimeRemaining('Deadline reached');
        } else {
          const days = Math.floor(diff / (1000 * 60 * 60 * 24));
          const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
          setTimeRemaining(`${days} days, ${hours} hours`);
        }
      }, 1000);

      return () => clearInterval(interval);
    }
  }, [plan]);

  const handleCheckIn = async () => {
    try {
      await checkIn();
      await refreshPlan();
      alert('Check-in successful! Deadline has been reset.');
    } catch (error) {
      console.error('Check-in failed:', error);
      alert('Check-in failed. Please try again.');
    }
  };

  if (!connected) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <button
          onClick={connect}
          className="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
        >
          Connect Stellar Wallet
        </button>
      </div>
    );
  }

  if (loading) {
    return <div className="flex items-center justify-center min-h-screen">Loading...</div>;
  }

  if (!plan) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <div className="text-center">
          <h2 className="text-2xl font-bold mb-4">No Inheritance Plan Found</h2>
          <a
            href="/create-plan"
            className="px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700"
          >
            Create Inheritance Plan
          </a>
        </div>
      </div>
    );
  }

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="mb-8">
        <h1 className="text-3xl font-bold mb-2">Inheritance Plan Dashboard</h1>
        <p className="text-gray-600">Owner: {publicKey}</p>
      </div>

      {/* Status Card */}
      <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div>
            <h3 className="text-sm font-medium text-gray-500 mb-1">Status</h3>
            <p className={`text-2xl font-bold ${plan.is_distributed ? 'text-red-600' : 'text-green-600'}`}>
              {plan.is_distributed ? 'Distributed' : 'Active'}
            </p>
          </div>
          <div>
            <h3 className="text-sm font-medium text-gray-500 mb-1">Time Until Deadline</h3>
            <p className="text-2xl font-bold text-blue-600">{timeRemaining}</p>
          </div>
          <div>
            <h3 className="text-sm font-medium text-gray-500 mb-1">Beneficiaries</h3>
            <p className="text-2xl font-bold">{plan.beneficiaries.length}</p>
          </div>
        </div>

        {!plan.is_distributed && (
          <button
            onClick={handleCheckIn}
            className="mt-6 w-full px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 font-medium"
          >
            Check In Now
          </button>
        )}
      </div>

      {/* Asset Balances */}
      <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
        <h2 className="text-xl font-bold mb-4">Asset Balances</h2>
        <AssetBalance assets={plan.assets} />
      </div>

      {/* Beneficiaries */}
      <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
        <h2 className="text-xl font-bold mb-4">Beneficiaries</h2>
        <BeneficiaryList beneficiaries={plan.beneficiaries} />
      </div>

      {/* Check-in Timeline */}
      <div className="bg-white rounded-lg shadow-lg p-6">
        <h2 className="text-xl font-bold mb-4">Check-In History</h2>
        <Timeline ownerAddress={publicKey} />
      </div>
    </div>
  );
};
```

  Getting Started

 Prerequisites

- **Rust** 1.70+ (for smart contracts)
- **Node.js** 18+ (for backend and frontend)
- **PostgreSQL** 14+ (for backend database)
- **Stellar CLI** (soroban-cli)
- **Freighter Wallet** (browser extension)

  Installation

  1. Clone the Repositories

```bash
git clone https://github.com/jhayniffy/legacychain-executor-stellar-contract.git
git clone https://github.com/jhayniffy/legacychain-executor-stellar-backend.git
git clone https://github.com/jhayniffy/legacychain-executor-stellar-frontend.git
```

 2. Setup Smart Contracts

```bash
cd legacychain-executor-stellar-contract
cargo build --target wasm32-unknown-unknown --release
soroban contract deploy --wasm target/wasm32-unknown-unknown/release/inheritance_contract.wasm --network testnet
```

 3. Setup Backend

```bash
cd legacychain-executor-stellar-backend
npm install
cp .env.example .env
# Edit .env with your configuration
npm run migrate
npm run dev
```

 4. Setup Frontend

```bash
cd legacychain-executor-stellar-frontend
npm install
cp .env.example .env
# Edit .env with backend API URL
npm run dev
```

  Environment Variables

 Backend (.env)
```env
DATABASE_URL=postgresql://user:password@localhost:5432/legacychain
STELLAR_NETWORK=testnet
STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
CONTRACT_ADDRESS=<your-deployed-contract-address>
EMAIL_SERVICE=smtp.gmail.com
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
PORT=3000
```

  Frontend (.env)
```env
VITE_API_URL=http://localhost:3000
VITE_STELLAR_NETWORK=testnet
VITE_CONTRACT_ADDRESS=<your-deployed-contract-address>
```

  Key Features

- **Dead Man's Switch**: Automatic asset distribution after 1 year of inactivity
-  **Multi-Asset Support**: XLM and all Stellar tokens
- **Flexible Beneficiaries**: Add/remove/update beneficiaries and allocations
- **Check-In System**: Simple one-click check-in to reset deadline
- **Notifications**: Email alerts at 90, 30, 7, and 1 day before deadline
- **Emergency Override**: Cancel plan and withdraw assets anytime
-  **Secure**: Built on Stellar's secure blockchain with Soroban smart contracts
-  **Property-Based Testing**: Comprehensive test coverage with formal verification

 License

MIT License - see LICENSE file for details

C