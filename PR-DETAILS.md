## Overview

This PR introduces a complete decentralized auction system for real estate transactions on the Stacks blockchain. The implementation provides transparent property listing management and fair bidding mechanisms.

## Smart Contracts Added

### auction-listing.clar (254 lines)

Property registration and auction lifecycle management contract featuring:

- **Property Registration**: Register properties with complete metadata including title, description, location, and pricing parameters
- **Auction Status Management**: Track properties through pending, active, completed, and cancelled states
- **Time-based Controls**: Block-height-based auction start and end times
- **Seller Permissions**: Owner-only functions for starting, completing, and cancelling auctions
- **Property Metadata**: Additional property details including type, size, bedrooms, bathrooms, year built, and images
- **Query Functions**: Read-only access to property data, auction status, and time remaining

Key functions:
- `register-property`: Create new property listings with starting and reserve prices
- `set-property-metadata`: Add detailed property information
- `start-auction`: Activate auction with specified duration
- `complete-auction`: Finalize auction after end time
- `cancel-auction`: Cancel pending or active auctions
- `is-auction-active`: Check if auction is currently accepting bids
- `get-auction-time-remaining`: Calculate blocks until auction ends

### bid-engine.clar (266 lines)

Bidding logic and winner determination contract featuring:

- **Bid Placement**: Submit bids with automatic validation against minimum increments (5% increase)
- **Bid Tracking**: Complete history of all bids per property and per bidder
- **Highest Bid Management**: Real-time tracking of winning bid for each property
- **Bid Withdrawal**: Allow non-winning bidders to withdraw their bids
- **Winner Finalization**: Determine and record auction winners
- **Refund Calculation**: Calculate refund amounts for non-winning bidders

Key functions:
- `place-bid`: Submit a bid with automatic increment validation
- `withdraw-bid`: Withdraw non-winning bids
- `finalize-auction`: Record the final winner and winning amount
- `get-highest-bid`: Query current highest bid for a property
- `calculate-min-bid`: Compute minimum acceptable bid based on current highest
- `is-winning-bidder`: Check if a principal is the current highest bidder
- `get-bidder-refund-amount`: Calculate total refund amount for bidder

## Technical Details

- **No Cross-Contract Calls**: Both contracts operate independently for simplicity and security
- **Block-Height Timing**: Uses `stacks-block-height` for all time-based operations
- **Data Structure**: Efficient map-based storage for properties, bids, and relationships
- **Error Handling**: Comprehensive error constants for all failure scenarios
- **Read-Only Functions**: Gas-efficient query functions for UI integration

## Security Features

- Seller authorization checks on all property management functions
- Bid amount validation with minimum increment enforcement
- Prevention of withdrawal for current winning bids
- Status-based auction lifecycle enforcement
- Principal-based ownership verification

## Testing

Both contracts pass `clarinet check` validation with zero errors. The implementation includes TypeScript test scaffolding ready for comprehensive test coverage.

## Architecture

The system uses a two-contract architecture:
1. **auction-listing**: Manages the property inventory and auction configuration
2. **bid-engine**: Handles all bidding activity and winner determination

This separation ensures clean responsibilities and allows independent upgrades to either auction mechanics or bidding logic.
