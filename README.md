# Auction System

A simple console-based auction system implemented in Java. This application allows users to register, create auction listings, place bids, and manage auctions through an interactive command-line interface.

## Features

- **User Management**: Register and login functionality for users
- **Auction Creation**: Users can create auctions for items with descriptions and starting bids
- **Bidding System**: Users can place bids on active auctions with validation
- **Auction Listing**: View all active auctions with current bid amounts and seller information
- **Interactive Console**: Menu-driven interface for easy interaction

## Project Structure

```
auction_system/
├── AuctionSystem.java    # Main application file containing all classes
└── README.md            # Project documentation
```

## Classes

### `User`
Represents a user in the system.
- **Attributes**: `username`, `password`, `itemsForSale`
- **Methods**: `getUsername()`, `getPassword()`, `getItemsForSale()`, `addItemForSale()`

### `Item`
Represents an item up for auction.
- **Attributes**: `itemName`, `description`, `startingBid`
- **Methods**: `getItemName()`, `getDescription()`, `getStartingBid()`

### `Auction`
Manages the auction state and bidding process.
- **Attributes**: `item`, `currentBid`, `seller`, `isOpen`
- **Methods**: `placeBid()`, `closeAuction()`, getters for all attributes

### `AuctionSystem`
Main class that orchestrates the auction system.
- **Attributes**: `users`, `auctions`
- **Methods**:
  - `registerUser()` - Register a new user
  - `loginUser()` - Authenticate and login a user
  - `createAuction()` - Create a new auction listing
  - `listActiveAuctions()` - Display all active auctions
  - `placeBid()` - Place a bid on an auction

## How to Run

### Prerequisites
- Java Development Kit (JDK) 8 or higher

### Compilation
```bash
javac AuctionSystem.java
```

### Execution
```bash
java AuctionSystem
```

## Usage Flow

1. **Register Users**: The system prompts for 3 user registrations on startup
2. **Login**: Enter credentials to authenticate
3. **Create Auction**: Logged-in user can create an auction by providing:
   - Item name
   - Item description
   - Starting bid amount
4. **View Auctions**: List all active auctions with current bids
5. **Place Bids**: Two users can place bids on the listed item
   - Bids must be higher than the current bid
6. **Continue or Exit**: Choose to perform another auction cycle or exit

## Example Session

```
Enter username for user1: alice
Enter password for user1: pass123
User alice registered successfully.
Enter username for user2: bob
Enter password for user2: pass456
User bob registered successfully.
Enter username for user3: charlie
Enter password for user3: pass789
User charlie registered successfully.

Enter username for login: alice
Enter password for login: pass123
Welcome, alice!

Enter item name: Vintage Watch
Enter item description: A rare 1950s mechanical watch
Enter starting bid: 100.00
Auction created for Vintage Watch.

Listing active auctions...
Item: Vintage Watch, Current Bid: $100.0, Seller: alice

Enter your username to place a bid: bob
Enter item name to bid on: Vintage Watch
Enter bid amount: 150.00
bob placed a bid of $150.0 on Vintage Watch

Enter your username to place a bid: charlie
Enter item name to bid on: Vintage Watch
Enter bid amount: 200.00
charlie placed a bid of $200.0 on Vintage Watch

Do you want to perform another action? (yes/no): no
```

## Input Validation

- Starting bid and bid amounts must be valid numbers
- Bids must be higher than the current bid to be accepted
- User must exist to create auctions or place bids
- Auction must be active to place bids

## Limitations

- No persistent storage (data is lost when program exits)
- Single-item auction flow per session cycle
- No bid history tracking
- No winner determination at auction close
- Passwords stored in plain text (not for production use)

## Future Enhancements

- Database integration for persistent storage
- Multi-threading for concurrent auction management
- Web interface using JavaFX or web framework
- Bid history and auction analytics
- Email notifications for outbid alerts
- Reserve price and auction end time features
- Secure password hashing
