# Requirements
## 1. Functional Requirements
These define the core features and functionality of the application.

### Consumer App
* Choice of nostrlivery node.
* User registration and login using Nostr keys (nsec and npub).
* Browse nearby companies based on location.
* Search for companies using npub or name.
* Place delivery orders (with item details, delivery address, and payment).
* Rate companies and drivers after order completion.
* View order history.

### Driver App
* Choice of nostrlivery node.
* User registration and login using Nostr keys (nsec and npub).
* Accept or decline association requests from companies.
* Set pricing model (e.g., per kilometer or other parameters).
* Accept or reject delivery orders.
* View routing information for deliveries.
* Rate clients after deliveries.
* Check delivery history.

### Company App
* Choice of nostrlivery node.
* Company registration and login using Nostr keys (nsec and npub).
* Manage associated drivers (add/remove).
* Receive and manage delivery orders.
* View delivery and payment history.

### Backend Node
* Interact with the Nostr protocol to handle communication:
> * Publish and subscribe to Nostr events.
> * Manage communication with Nostr relays.
* Generate invoices for orders based on distance and pricing.
* Implement an HTLC (Hash Time Lock Contract) mechanism for payments:
> * Split payments into driver, company, and node shares.
> * Unlock payments upon passcode receipt.
> * Return payments to the consumer if a timelock expires.
* Store application data as Nostr events:
> * Orders
> * Delivery history
> * Ratings and reviews
* Handle dispute resolution, such as timeout conditions.
* Calculate and store a small fee for operational costs.

## 2. Non-Functional Requirements
These define the quality attributes of the application.

### Performance
* The system should handle a high number of concurrent users and events.
* Payments and order confirmations should be processed in near real-time.
* Ensure low-latency communication with Nostr relays.

### Scalability
* Support a growing number of users, orders, and relays.
* Nodes should be able to scale horizontally by adding more instances.

### Reliability
* Ensure delivery and payment processes are fault-tolerant.
* Implement fallback mechanisms for failed or delayed deliveries.

### Security
* Use secure Nostr key pairs (nsec and npub) for authentication.
* Encrypt sensitive data such as order details and payment information.
* Prevent tampering with events by verifying their integrity on the Nostr network.

### Decentralization
* Avoid dependency on a single relay or server for communication.
* Allow users to choose their preferred Nostr relay.

## 3. Additional Requirements
* Reputation System: Algorithm for managing and aggregating user ratings while preventing spam and bot abuse.
* Localization: Support for multiple languages and regional preferences.
* Fallback Mechanisms: In case of relay failure, switch to another relay seamlessly. (?)
* User Documentation: Provide clear documentation for using apps and understanding the decentralized model.