# Luminary Vault

> Temporal Staking Protocol for Sovereign Custody and Yield Optimization

## Overview

Luminary Vault is a next-generation temporal staking protocol built on the Stacks blockchain, enabling users to establish time-locked custody positions that generate sustainable yield through optimized reserve management. The protocol introduces a novel approach to decentralized finance by treating staked assets as temporal positions rather than traditional vaults, emphasizing the sovereign nature of custody and the temporal mechanics of yield generation.

## Core Concepts

### Custody Positions
Unlike conventional staking vaults, Luminary implements **custody positions** that represent sovereign control over time-locked assets. Each position is uniquely identified and tracked throughout its lifecycle from inception to dissolution.

### Temporal Lock Mechanism
Assets are secured through a temporal lock system measured in blockchain blocks, ensuring predictable unlocking times while generating consistent yield through the protocol's foundational yield mechanism.

### Sovereign Architecture
The protocol embraces a sovereign governance model where the authority maintains calibration rights over yield rates and levy structures, ensuring long-term sustainability and adaptability.

## Features

- **Establish Positions**: Create time-locked custody positions with customizable temporal locks
- **Harvest Distributions**: Claim accrued yield distributions at any time during the lock period
- **Prolong Lock**: Extend temporal locks to maintain position longevity
- **Dissolve Positions**: Retrieve principal plus remaining distributions after temporal lock expiration
- **Transparent Metrics**: Real-time visibility into aggregate reserves, position counts, and yield parameters

## Technical Specifications

### Parameters

- **Minimum Temporal Lock**: 144 blocks (~24 hours)
- **Foundational Yield**: 8% APY (800 basis points)
- **Sovereign Levy**: 2% of distributions (200 basis points)
- **Maximum Levy**: 10% ceiling (1000 basis points)
- **Position Limit**: 100 positions per custodian

### Yield Calculation

Distributions are calculated using the formula:

```
distributions = (magnitude × foundational_yield × temporal_delta) / (10000 × blocks_per_year)
```

Where `blocks_per_year = 52,560` (assuming 10-minute block times)

## Contract Functions

### Public Functions

#### `establish-position`
```clarity
(establish-position (magnitude uint) (temporal-lock uint))
```
Creates a new custody position with specified magnitude and lock duration.

#### `harvest-distributions`
```clarity
(harvest-distributions (position-id uint))
```
Claims accrued yield distributions for a given position.

#### `dissolve-position`
```clarity
(dissolve-position (position-id uint))
```
Withdraws principal and unseals position after temporal lock expiration.

#### `prolong-temporal-lock`
```clarity
(prolong-temporal-lock (position-id uint) (additional-blocks uint))
```
Extends the release block of an active position.

### Read-Only Functions

#### `get-position`
Retrieves detailed information about a specific custody position.

#### `get-custodian-positions`
Returns all position IDs associated with a custodian address.

#### `get-aggregate-reserves`
Returns the total value locked across all active positions.

#### `get-sovereign-metrics`
Provides protocol-wide statistics including reserves, position count, yield rate, and levy rate.

#### `calculate-distributions`
Computes pending yield distributions for a position without executing a harvest.

### Sovereign Functions

#### `calibrate-foundational-yield`
Adjusts the base APY for all positions (authority-only).

#### `calibrate-sovereign-levy`
Modifies the protocol fee percentage (authority-only, max 10%).