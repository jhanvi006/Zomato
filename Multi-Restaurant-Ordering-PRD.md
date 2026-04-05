# Product Requirements Document (PRD)
## Multi-Restaurant Ordering Feature for Zomato

**Document Version:** 1.0  
**Date:** April 5, 2026  
**Owner:** Product Management  
**Status:** Draft

---

## 1. Executive Summary

This PRD outlines the requirements for implementing a **multi-restaurant ordering** feature on Zomato that allows users to add items from multiple restaurants to a single cart and complete the purchase in one transaction. This feature addresses a key pain point in the user experience and is expected to increase order frequency, average order value, and user satisfaction.

---

## 2. Problem Statement

### Current State Issues
- Users can only order from one restaurant per order
- Users who want items from multiple restaurants must place separate orders
- This results in multiple delivery fees, longer aggregate delivery times, and a fragmented ordering experience
- Customers often abandon multi-restaurant shopping due to friction

### Market Context
- Competitor analysis shows similar features in DoorDash (DashPass multi-restaurant), Grab, and Swiggy
- User surveys indicate 30-40% of users want this capability
- Lost sales estimates: ~15-20% of potential orders due to single-restaurant limitation

---

## 3. Solution Overview

### Core Concept
Allow users to browse and add items from any restaurants (within defined boundaries) to a single unified cart, then checkout once with consolidated delivery and payment.

### Key Features
1. **Multi-Restaurant Shopping Cart** - Add items from different restaurants with clear visual separation
2. **Smart Routing & Delivery** - Optimize delivery routes or consolidate at fulfillment center
3. **Unified Checkout** - Single payment, order confirmation, and tracking interface
4. **Flexible Order Management** - Modify items pre-delivery, view consolidated tracking
5. **Cost Transparency** - Clear itemization of restaurant fees and single delivery charge

---

## 4. Target Users

### Primary Users
- **Convenience seekers** (40%) - Users ordering for groups, parties, or diverse palates
- **Office/Team orders** (30%) - Corporate groups with varied food preferences
- **Occasional explorers** (20%) - Users willing to try new restaurants in one trip
- **Budget-conscious** (10%) - Users attracted by single delivery fee model

### User Personas

**Persona 1: Rajesh (28, Office Manager)**
- Orders lunch for team
- Needs diverse menu options, cost-effective
- Wants simplified logistics and payment

**Persona 2: Priya (32, Parent)**
- Orders for family gatherings
- Serves multiple preferences and dietary requirements
- Values convenience and reliability

**Persona 3: Amit (24, Student)**
- Orders with roommates frequently
- Price-sensitive, wants variety
- Uses mobile-first experience

---

## 5. Goals & Success Metrics

### Primary Goals
1. Increase average order frequency by **15-25%** within 12 months
2. Increase average order value (AOV) by **20-30%**
3. Improve user retention by **10-15%**
4. Achieve 25-30% adoption rate among active users (6 months post-launch)

### Success Metrics

| Metric | Target | Timeline |
|--------|--------|----------|
| Feature Adoption Rate | 25-30% | 6 months |
| Multi-Restaurant Order % | 18-22% of total orders | 6 months |
| AOV Increase | +20-30% vs single-restaurant | 6 months |
| Customer Satisfaction | 4.2+ stars for feature | 3 months |
| Order Frequency Lift | +15-25% for feature users | 6 months |
| Delivery Time | -10% (consolidated routing) | 6 months |
| Cart Abandonment Rate | <8% for eligible orders | Ongoing |
| Platform Retention | +10-15% | 6 months |

---

## 6. Detailed Requirements

### 6.1 Functional Requirements

#### FR1: Multi-Restaurant Cart
- **FR1.1** - Users can add items from different restaurants to the same cart
- **FR1.2** - Cart displays items grouped by restaurant with clear visual separation
- **FR1.3** - Restaurant items remain independent (separate sub-orders internally)
- **FR1.4** - Users can add/remove items from any restaurant in the cart
- **FR1.5** - Cart tracks quantities, prices, and restaurant-specific customizations
- **FR1.6** - Minimum order value applies per restaurant, not cart-wide
- **FR1.7** - Real-time updates to cart when prices or availability change

#### FR2: Restaurant Selection & Boundaries
- **FR2.1** - Users can only select restaurants within a defined service zone
- **FR2.2** - Restaurants with overlapping delivery zones are eligible for multi-restaurant orders
- **FR2.3** - System suggests restaurants in the same zone during browsing
- **FR2.4** - Geographic constraints prevent out-of-zone restaurant combinations
- **FR2.5** - Admin can define multi-restaurant zones per city/region
- **FR2.6** - When maximum restaurants in cart is reached, users see "max capacity" messaging

#### FR3: Pricing & Fees
- **FR3.1** - Single delivery fee is calculated based on optimal routing (max pickup location distance)
- **FR3.2** - Restaurant-specific fees and charges remain independent
- **FR3.3** - Surcharges (rain, temporary, etc.) apply uniformly across order
- **FR3.4** - Promotional discounts remain restaurant-specific; avoid coupon stacking
- **FR3.5** - Clear itemized breakdown showing per-restaurant subtotals and total
- **FR3.6** - GST/Taxes calculated correctly across entities

#### FR4: Unified Checkout
- **FR4.1** - Single checkout flow for multi-restaurant orders
- **FR4.2** - Display combined order review (all restaurants consolidated)
- **FR4.3** - One delivery address for entire order (or prompt for address per restaurant if needed)
- **FR4.4** - Single payment method for entire order
- **FR4.5** - Generate one order confirmation with sub-orders organized by restaurant
- **FR4.6** - Option to reorder multi-restaurant orders as bundled sets

#### FR5: Order Tracking
- **FR5.1** - Show consolidated order tracking view
- **FR5.2** - Display each restaurant's status independently while maintaining unified view
- **FR5.3** - Indicate estimated delivery time for consolidated order (latest among all restaurants)
- **FR5.4** - Show which restaurants' orders are ready, preparing, or delayed
- **FR5.5** - Allow tracking from distinct sub-order level if needed

#### FR6: Order Modifications & Cancellations
- **FR6.1** - Pre-confirmation: full ability to modify cart (add/remove items, change quantities)
- **FR6.2** - Post-confirmation, pre-delivery: allow cancellation of individual restaurant items
- **FR6.3** - Partial refunds for cancelled restaurant items
- **FR6.4** - Notify affected restaurants of cancellations
- **FR6.5** - Adjust delivery fee if multi-restaurant context is lost (e.g., all but one restaurant cancelled)

#### FR7: Delivery & Logistics
- **FR7.1** - Optimize pickup sequence to minimize delivery time
- **FR7.2** - Group restaurants with overlapping zones for same delivery partner
- **FR7.3** - Consolidate items at fulfillment hub if available (phase 2)
- **FR7.4** - Support multiple delivery scenarios:
  - *Scenario A:* Delivery partner picks up sequentially, delivers together
  - *Scenario B:* Multiple delivery partners, coordinated delivery
- **FR7.5** - Clear communication with delivery partners about multi-restaurant pickups

---

### 6.2 Non-Functional Requirements

#### NFR1: Performance
- **NFR1.1** - Cart operations (add/remove/update) respond in <500ms
- **NFR1.2** - Checkout flow completes in <2s (excluding payment processing)
- **NFR1.3** - Multi-restaurant search loads results in <1.5s
- **NFR1.4** - Order tracking updates real-time with <5s latency

#### NFR2: Reliability & Availability
- **NFR2.1** - Feature available 24/7 (99.9% uptime SLA)
- **NFR2.2** - Graceful degradation to single-restaurant mode if multi-restaurant service fails
- **NFR2.3** - Data consistency: no orphaned orders or balancing issues

#### NFR3: Scalability
- **NFR3.1** - Support 10M+ concurrent users browsing multi-restaurant options
- **NFR3.2** - Support 100K+ simultaneous multi-restaurant orders
- **NFR3.3** - Database optimized for cart queries (indexed on user_id, restaurant_id)

#### NFR4: Security & Compliance
- **NFR4.1** - Encrypted storage of order data
- **NFR4.2** - PCI-DSS compliant payment handling
- **NFR4.3** - User data isolated: one user cannot modify another's order
- **NFR4.4** - Audit trail for all order modifications

#### NFR5: Accessibility
- **NFR5.1** - WCAG 2.1 AA compliance for multi-restaurant interface
- **NFR5.2** - Screen reader support for cart navigation
- **NFR5.3** - Clear error messaging for accessibility tools

---

## 7. User Stories & Use Cases

### User Stories

**US1: Browse & Add from Multiple Restaurants**
```
As a user searching for lunch with coworkers,
I want to browse and compare items from multiple nearby restaurants in one view,
So that I can easily add different items to one order instead of placing separate orders.

Acceptance Criteria:
- Can filter restaurants by cuisine type, rating, or distance
- Can see items from multiple restaurants side-by-side
- Can add items to cart without leaving current restaurant view
- Cart count updates in real-time
```

**US2: Review Order Across Restaurants**
```
As a user with items from 3 restaurants in my cart,
I want to see a clear breakdown of my order by restaurant with separate subtotals,
So that I understand what I'm paying for and can make informed modifications.

Acceptance Criteria:
- Order summary groups items by restaurant
- Each section shows subtotal, taxes, and restaurant-specific fees
- Consolidated delivery fee shown separately
- Can modify items per restaurant before checkout
```

**US3: Manage Delivery & Payment Consolidation**
```
As a user checking out a multi-restaurant order,
I want to confirm one delivery address and pay once,
So that I don't need to repeat information or make multiple payments.

Acceptance Criteria:
- Single delivery address input
- Estimated delivery time is the latest among all restaurants
- One payment pop-up with total amount
- Confirmation shows order created successfully
```

**US4: Track Multi-Restaurant Order**
```
As a user with a multi-restaurant order,
I want to see real-time status of each restaurant's preparation and delivery,
So that I know when to expect my food and which part of the order is delayed.

Acceptance Criteria:
- Tracking view shows all restaurants in one screen
- Status updates in real-time (preparing, ready, out for delivery, etc.)
- Can identify which restaurant is causing delays
- Estimated delivery time updates dynamically
```

**US5: Cancel Individual Restaurant Items**
```
As a user who wants to reduce my order cost,
I want to remove items from one restaurant after checkout but before delivery,
So that I only pay for what I need.

Acceptance Criteria:
- Can cancel specific restaurant items pre-delivery
- Receives refund for cancelled items
- Delivery fee adjusted if necessary
- Affected restaurant is notified
```

### Use Cases

**UC1: College Hostel Lunch Order**
- 6 students want lunch; each prefers different cuisine
- They pool money via UPI
- One person orders from 4 restaurants to one address
- Delivery arrives consolidated; students collect their items
- Expected AOV lift: +150%

**UC2: Corporate Catering**
- Manager orders for 50-person team meeting
- Needs 3 different cuisines, multiple dietary preferences
- Orders from 4 restaurants with single delivery
- Consolidated tracking and simplified payment approvals

**UC3: Family Gathering**
- Parent orders for 20-person party
- Elderly prefer North Indian, kids prefer Chinese, teens prefer pizzas
- Combines restaurants in one order, single address
- Saves on multiple delivery fees (~₹200-300)

**UC4: Impulse Shopping Recovery**
- User has 2 restaurants in cart, abandons at checkout
- Reminder notification: "Complete your order from 2 restaurants"
- Users' likelihood to convert increases by 60%

---

## 8. Design Considerations

### 8.1 User Interface/Experience

#### Cart Interface
- **Visual Separation:** Use distinct color-coded tabs or sections per restaurant
- **Add to Cart Flow:** Quick-add buttons with restaurant indicator
- **Cart Indicator:** Show count and distinct indicators for number of restaurants
- **Minimum Order:** Display per-restaurant MOU requirements clearly
- **Smart Suggestions:** "Add from [restaurant Y] to match zone with [restaurant X]"

#### Checkout Experience
- **One-Page Checkout:** Minimize steps (address → payment → confirm)
- **Order Summary:** Group by restaurant with expandable details
- **Dynamic Pricing:** Show delivery fee calculation logic
- **Payment:** Single payment method selection

#### Tracking Page
- **Timeline View:** Chronological updates from all restaurants
- **Status Cards:** Each restaurant's status in compact card format
- **ETA Convergence:** Show when all orders will arrive (latest time)
- **Partner Communication:** Show delivery partner assigned (if available)

### 8.2 Recommendation & Discovery

- **Smart Suggestions:** "Popular combinations" based on user segments
- **Bundled Recommendations:** "Trending multi-restaurant combos"
- **Personalization:** Suggest complementary restaurants based on past orders
- **Filters:** "Good for multi-restaurant orders" tag on restaurants
- **Promotions:** Special discounts for multi-restaurant orders (e.g., extra cashback)

### 8.3 Visual Design Principles
- Use restaurant logos/colors to differentiate sections
- Clear iconography for restaurant status, delivery fee, and time
- Simplify to avoid cognitive overload despite multi-restaurant complexity
- Consistent with existing Zomato design language

---

## 9. Technical Considerations

### 9.1 Backend Architecture

#### Data Model Changes
```
Order (existing, enhanced)
├── order_id (PK)
├── user_id (FK)
├── is_multi_restaurant (boolean)
├── total_amount
├── delivery_fee
├── status

SubOrder (new)
├── sub_order_id (PK)
├── order_id (FK)
├── restaurant_id (FK)
├── subtotal
├── restaurant_status
├── items (array of OrderItem)

OrderItem (existing, no change)
├── item_id
├── quantity
├── price
├── customizations

DeliveryZone (new/enhanced)
├── zone_id (PK)
├── restaurants[] (list of eligible multi-restaurant restaurants)
├── max_restaurants_per_order (configurable, e.g., 5-10)
```

#### API Changes
- `POST /api/cart/add-item` - Enhanced to support multi-restaurant
- `POST /api/checkout/multi-restaurant` - New endpoint for unified checkout
- `GET /api/orders/{order_id}/tracking` - Enhanced for multi-restaurant tracking
- `POST /api/orders/{order_id}/sub-orders/{sub_order_id}/cancel` - New for item-level cancellation
- `GET /api/restaurants/multi-restaurant-compatible` - New for zone-based suggestions

#### Microservices Integration
- **Cart Service:** Enhanced to support multi-restaurant cart state
- **Order Service:** Create multi-order wrapper with sub-orders
- **Delivery Service:** Optimize routing for multi-pickup scenarios
- **Payment Service:** Single charge, distribute to restaurants
- **Notification Service:** Separate notifications per sub-order while providing unified tracking

### 9.2 Database Considerations
- **Indexing:** Fast queries on (user_id, is_multi_restaurant), (zone_id, restaurant_id)
- **Sharding:** Partition by user_id for cart operations; by order_id for order history
- **Caching:** Cache zone configurations, restaurant eligibility lists, and popular combinations
- **Transaction Handling:** Distributed transactions for ensuring all sub-orders succeed or all fail

### 9.3 Delivery & Logistics Integration
- **Routing Optimization:** Use geospatial algorithms to calculate optimal pickup sequence
- **Fulfillment Hub:** (Phase 2) Option to consolidate at hubs near user's delivery zone
- **Partner Assignment:** Assign delivery partner based on max pickup distance
- **Real-Time Sync:** Sync sub-order statuses from each restaurant to central Order Service

### 9.4 Payment Processing
- **Single Charge:** Charge user once for entire order
- **Settlement:** Distribute to restaurants per sub-order (accounting for Zomato's commission)
- **Refund Handling:** Handle partial refunds for cancelled items
- **PCI Compliance:** No changes; existing payment gateway maintained

### 9.5 Analytics & Monitoring
- **Metrics Tracking:** 
  - Multi-restaurant order volume
  - AOV by order type
  - Adoption by region/segment
  - Cart abandonment funnels
- **Debugging:** Order tracing across sub-orders
- **Alerting:** Flag if delivery time exceeds threshold by sub-order

---

## 10. Rollout Plan

### Phase 1: Beta (Weeks 1-8)
- **Scope:** Limited to 2 cities (e.g., Bangalore, Mumbai)
- **User Selection:** Opt-in beta via notification; ~50K users
- **Restaurants:** 100-200 partnered restaurants per city in overlapping zones
- **Monitoring:** Real-time dashboards for adoption, orders, issues
- **Feedback:** Weekly surveys; in-app feedback widget
- **Success Criteria:** 
  - 15% adoption among beta users
  - 4.0+ stars on feature feedback
  - <2% defect rate
  - <500ms add-to-cart latency

### Phase 2: Soft Launch (Weeks 9-16)
- **Scope:** Expand to 5 cities
- **User Selection:** Gradual rollout (10% → 25% → 50% of user base)
- **Restaurants:** Scale to 300-500 restaurants per city
- **Refinements:** Based on Phase 1 feedback
- **Monitoring:** Advanced telemetry; performance tuning
- **Success Criteria:**
  - 20% adoption
  - Multi-restaurant orders: 10-12% of total orders
  - +15% lift in order frequency for users accessing feature
  - No critical production issues

### Phase 3: General Availability (Weeks 17-20)
- **Scope:** All cities with Zomato presence
- **Rollout:** 100% to all users
- **Restaurants:** Open to all eligible restaurants
- **Marketing:** Campaign promoting multi-restaurant orders, cost savings, convenience
- **Optimization:** Full feature suite (recommendations, bundled promotions, etc.)
- **Success Criteria:**
  - 25-30% adoption
  - Multi-restaurant orders: 18-22% of total orders
  - AOV +20-30%
  - Customer satisfaction: 4.2+ stars
  - Sustained performance metrics

### Phase 4: Enhancement (Ongoing post-launch)
- **Fulfillment Hub Integration:** (Month 3+)
- **Advanced Recommendations:** ML-based combo suggestions
- **Subscription Integration:** ZomatoPro benefits for multi-restaurant orders
- **Marketplace Expansion:** Non-food items + food multi-restaurant combos

---

## 11. Risk Analysis & Mitigation

### Risk 1: Delivery Network Strain
**Impact:** Increased delivery complexity; longer ETAs; delivery partner dissatisfaction

**Mitigation:**
- Gradual rollout per zone to monitor supply impact
- Incentive surge: Higher delivery fees for multi-restaurant orders during initial phase
- Partner training on multi-restaurant pickups
- Real-time monitoring of delivery SLA; escalation protocols

### Risk 2: Restaurant Friction
**Impact:** Restaurants refuse to participate; complexity in their operations

**Mitigation:**
- Pilot with willing restaurant partners first
- Simplify restaurant interface (alert system, clear multi-restaurant order indicators)
- Competitive commission structure incentive for multi-restaurant orders
- Dedicated support team for restaurant issues

### Risk 3: Execution Complexity
**Impact:** Development delays; quality issues; user experience degradation

**Mitigation:**
- Agile sprints with weekly reviews
- Comprehensive testing (unit, integration, end-to-end, load testing)
- Canary deployments; quick rollback mechanisms
- Feature flags to enable/disable per region if needed

### Risk 4: User Confusion
**Impact:** Low adoption; high support tickets; negative reviews

**Mitigation:**
- Clear UI/UX design with visual separation
- In-app onboarding/tutorial for new users
- In-app help widget with FAQs
- Customer support training on multi-restaurant orders

### Risk 5: Payment & Settlement Issues
**Impact:** Revenue leakage; trust issues; regulatory compliance problems

**Mitigation:**
- Comprehensive testing of payment flows (especially edge cases like partial cancellations)
- Audit trail for all transactions
- Manual reconciliation initially; automated checks later
- Compliance review with financial/legal teams

### Risk 6: Data Consistency
**Impact:** Lost refunds; incorrect order states; financial blackholes

**Mitigation:**
- Distributed transaction framework (e.g., saga pattern)
- Comprehensive logging and monitoring
- Manual cleanup procedures if inconsistencies detected
- Regular data audits

### Risk 7: Competition Response
**Impact:** Feature parity quickly achieved; market differentiation diminishes

**Mitigation:**
- Superior UX and performance as primary differentiators
- Strategic partnerships with restaurants (exclusive bundles)
- Strategic pricing and promotion (loss leader if necessary)
- Rapid feature iteration (Phase 4 enhancements)

---

## 12. Success Criteria & KPIs

### Primary KPIs (Month 1-6)
| KPI | Baseline | Target | Timeline |
|-----|----------|--------|----------|
| Adoption Rate | 0% | 25-30% | 6 months |
| Multi-Restaurant Orders % | 0% | 18-22% of total | 6 months |
| AOV Lift | 0% | +20-30% | 6 months |
| Feature Stickiness | N/A | 60%+ repeat usage | 6 months |
| CSAT Score | N/A | 4.2+ / 5.0 | 3 months |

### Secondary KPIs
| KPI | Target |
|-----|--------|
| Cart AOV (multi-restaurant) | +30-40% vs single-restaurant |
| Delivery Time | -8-12% (consolidated routing) |
| User Retention Lift | +10-15% |
| Delivery Fee Revenue | +40-50% (volume offset by lower fee) |
| Restaurant NPS | 40+ (satisfaction with model) |

### Monitoring Dashboard
- Real-time adoption curve
- Multi-restaurant orders funnel (browse → add → checkout → complete)
- Phase-over-phase performance comparison
- City-wise performance heat map
- Delivery SLA tracking
- Support ticket volume by category

---

## 13. Assumptions & Dependencies

### Assumptions
1. Restaurants will support multi-restaurant orders without resistance
2. Delivery partners can optimize for sequential pickups
3. User demand is sufficient to justify development investment
4. Infrastructure can scale to 2-3x current transaction volume
5. Regulatory environment remains stable (GST, FDI policies)

### Dependencies
1. **Delivery Partner App:** Must support multi-restaurant order UI
2. **Restaurant Management System:** Integration for sub-order management
3. **Analytics Infrastructure:** Real-time dashboards
4. **ML/Data Platform:** For recommendations and personalization
5. **Payment Gateway:** Ensure scale and stability

---

## 14. Open Questions & Future Exploration

1. **Fulfillment Hub Model:** Can we consolidate at hubs to reduce delivery costs long-term?
2. **Subscription Integration:** How does ZomatoPro integrate (free delivery across all sub-orders)?
3. **Alcohol + Food:** Can we support multi-restaurant orders with alcohol (regulatory constraints)?
4. **Inter-City Multi-Restaurant:** Can this work across delivery zones or neighboring cities?
5. **B2B Integration:** Can corporate accounts use multi-restaurant for expanded choice?
6. **Bundled Promos:** Can we create AI-driven "combos" for regular order patterns?
7. **Loyalty Integration:** How do loyalty points aggregate across restaurants in one order?

---

## 15. Approval & Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [PM Name] | __ | __ |
| Engineering Lead | [Eng Lead] | __ | __ |
| Design Lead | [Design Lead] | __ | __ |
| Operations Lead | [Ops Lead] | __ | __ |
| CFO/Finance | [Finance] | __ | __ |

---

## 16. Appendix

### A. Competitive Analysis Summary

| Competitor | Feature | Approach | Learnings |
|-----------|---------|----------|-----------|
| DoorDash | Multi-merchant "Collections" | Grouping by cuisine/theme | Clear visual separation works |
| Grab | Multi-restaurant multi-order | Sequential delivery partner pickups | Partner coordination is key |
| Swiggy Genie | Multi-pickup delivery service | Hub-based consolidation | Hubs reduce delivery cost but add latency |
| Uber Eats | Limited multi-restaurant | Via Promotions only | Needs to be core feature, not promo |

### B. UI/UX Mockup References
- [Link to Figma design file with cart interface]
- [Link to checkout flow wireframes]
- [Link to tracking page mockups]
- [Link to restaurant zone suggestions mockup]

### C. Technical Architecture Diagram
- [Link to system architecture showing microservices]
- [Link to database schema diagram]
- [Link to API contract specifications]

### D. Glossary
- **Sub-Order:** Individual order from one restaurant within a multi-restaurant order
- **Multi-Restaurant Order:** Single order that contains items from 2+ restaurants
- **Delivery Zone:** Geographic area where multi-restaurant orders are eligible
- **MOU:** Minimum Order Unit/Value required by a restaurant
- **Settlement:** Process of distributing payment to restaurants and Zomato

---

**Document History:**
- v1.0 (April 5, 2026): Initial comprehensive PRD

**Next Review Date:** [After Phase 1 completion or 8 weeks from approval]
