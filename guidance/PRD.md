# Santos Populares Toilet Finder App - Product Requirements Document

## Executive Summary

A mobile application to help festival-goers find accessible toilet facilities during the Santos Populares festivals in Portugal (particularly in Lisbon, Porto, and other participating cities). The app leverages blockchain tokenization to incentivize crowd-sourced data while providing offline-first functionality for crowded festival environments.

## Problem Statement

The Santos Populares festivals attract massive crowds to Portuguese cities, creating significant challenges in finding available, clean toilet facilities. Current pain points include:

- **Limited public toilet infrastructure** - Research shows Lisbon has notably few public toilets, with many historical facilities having been removed or repurposed
- **Overcrowding** - Festival periods see extreme congestion around existing facilities
- **Navigation difficulties** - Tourists and visitors struggle to locate facilities in unfamiliar neighborhoods
- **Accessibility gaps** - Limited information about wheelchair-accessible facilities

## Product Goals

### Primary Objectives
- **Reduce toilet search time** during festival periods by 60%
- **Improve festival experience** for families, elderly, and disabled attendees
- **Build comprehensive database** of toilet locations across Portuguese festival cities
- **Create sustainable crowd-sourcing model** through blockchain incentivization

### Success Metrics
- 10,000+ active users during Santos Populares period
- 500+ verified toilet locations across participating cities
- 70%+ user retention across festival weekend
- 1,000+ blockchain token transactions for data contributions

## Target Users

### Primary Users
- **Festival tourists** (international and domestic visitors)
- **Local families** attending festivals with children
- **Elderly festival-goers** requiring frequent access
- **People with disabilities** needing accessible facilities

### Secondary Users
- **Local residents** navigating crowded neighborhoods during festivals
- **Business owners** wanting to promote their customer facilities

## Core Features

### MVP Features

#### 1. Toilet Location Map
- **Offline-first map** with pre-cached festival area data
- **GPS-based navigation** to nearest facilities
- **Facility type indicators** (public, customer-only, accessible)
- **Basic facility information** (cost, opening hours, accessibility)

#### 2. Crowd-Sourced Data Collection
- **Blockchain token rewards** for verified toilet submissions
- **Photo upload capability** for facility verification
- **Simple check-in system** for location confirmation
- **Community reporting** for facility status updates

#### 3. Search & Filter
- **Proximity-based search** from current location
- **Accessibility filters** (wheelchair accessible, baby changing)
- **Cost filters** (free, paid, customer-only)
- **Open now filter** based on operating hours

### Premium Features (Freemium Model)

#### 1. Hidden Toilet Access
- **Exclusive locations** not visible to free users
- **Business partnerships** for customer toilet access
- **Premium facility ratings** and detailed amenity information

#### 2. Advanced Features
- **Route optimization** for multiple stops
- **Real-time crowding estimates** based on user activity
- **Personalized recommendations** based on accessibility needs

## Data Sources & Integration

### Public Data Sources

#### Government Open Data
- **Portugal National Portal**: dados.gov.pt provides access to Portuguese public administration datasets with close to 10,000 datasets covering diverse categories
- **Municipal data**: Research shows limited public toilet open data availability in Portugal compared to UK initiatives

#### OpenStreetMap Integration
- **Amenity data**: Use amenity=toilets tag to identify public toilet locations with detailed attributes including accessibility, opening hours, and access restrictions
- **Real-time updates**: Community-maintained facility information
- **Comprehensive tagging**: Wheelchair accessibility, gender facilities, paper supply status

#### Commercial Sources
- **Google Maps API**: Restaurant and business toilet facilities
- **Business directory integration**: Customer toilet locations
- **Municipal partnership data**: Council-maintained facilities

### Data Quality & Verification

#### Blockchain Token System
- **Verification rewards**: Users earn tokens for submitting accurate location data
- **Photo verification**: Token rewards for facility photos
- **Community validation**: Token rewards for verifying existing submissions
- **Reputation system**: Higher token earnings for users with verified contribution history

#### Data Accuracy Measures
- **Multi-source verification**: Cross-reference OpenStreetMap, Google Maps, and user submissions
- **Temporal validation**: Regular check-ins to confirm facility availability
- **Community moderation**: User reporting system for incorrect information

## Technical Architecture

### Mobile App Requirements

#### Offline-First Design
- **Pre-cached map data** for festival areas downloaded at app install
- **Local database** with toilet locations and metadata
- **Offline token transaction queuing** with sync when connectivity restored
- **Cached facility photos** for offline viewing

#### Platform Support
- **Native iOS and Android** applications
- **Progressive Web App** for broader device compatibility
- **Minimum OS requirements**: iOS 12+, Android 8.0+

#### Core Technologies
- **Mapping**: MapBox SDK for offline mapping capabilities
- **Blockchain**: Lightweight blockchain integration for token management
- **Database**: SQLite for local data storage
- **Sync**: Background synchronization when network available

### Backend Infrastructure

#### API Architecture
- **RESTful API** for data synchronization
- **Blockchain integration** for token management
- **Photo storage** and optimization service
- **Analytics tracking** for usage patterns

#### Data Management
- **Facility database** with comprehensive metadata
- **User contribution tracking** for token rewards
- **Photo moderation** and verification workflows
- **Performance monitoring** and optimization

## User Experience Design

### Core User Journey

#### Primary Flow: Finding a Toilet
1. **App launch** → GPS location detection
2. **Map view** → Nearby facilities display
3. **Facility selection** → Details and navigation
4. **Navigation** → GPS directions to selected facility
5. **Check-in** → Optional facility status update (token reward)

#### Contribution Flow: Adding a Toilet
1. **Add facility button** → Location pin placement
2. **Facility details** → Type, accessibility, hours input
3. **Photo upload** → Facility verification image
4. **Submission** → Blockchain token reward processing
5. **Community validation** → Other users verify submission

### Interface Design Principles
- **Simplicity**: Minimal taps to find nearest toilet
- **Accessibility**: High contrast, large touch targets, screen reader support
- **Offline indication**: Clear status of data freshness and connectivity
- **Multilingual**: Portuguese, English, Spanish, French support

## Business Model

### Freemium Structure

#### Free Tier
- **Basic toilet locations** (public facilities, major venues)
- **Standard search and filter** capabilities
- **Basic navigation** to facilities
- **Limited token earning** potential

#### Premium Tier (€2.99/month during festival season)
- **Exclusive hidden toilets** (additional 40% more locations)
- **Premium business partnerships** (guaranteed customer access)
- **Advanced features** (route optimization, crowd estimates)
- **Enhanced token earning** (2x token multiplier)
- **Priority support** and feature access

### Revenue Streams
1. **Premium subscriptions** (primary revenue)
2. **Business partnerships** (secondary revenue from toilet access agreements)
3. **Token marketplace** (transaction fees on token trading)
4. **Data licensing** (anonymized usage data to municipal authorities)

## Launch Strategy

### Pre-Festival Preparation (6 months before Santos Populares)
- **Data collection** from public sources and OpenStreetMap
- **Business partnership** negotiations with cafés and venues
- **Beta testing** with local community groups
- **Blockchain token system** development and testing

### Festival Season Launch
- **Soft launch** 2 weeks before main festival dates
- **Community seeding** with local contributors for initial data verification
- **Social media campaign** targeting tourists and festival attendees
- **Partnership activation** with tourism boards and festival organizers

### Post-Festival Growth
- **Data validation** and cleanup based on festival usage
- **Feature iteration** based on user feedback
- **Partnership expansion** to additional Portuguese cities
- **Year-round maintenance** for updated facility information

## Risk Assessment & Mitigation

### Technical Risks
- **Network congestion** during festivals → Offline-first architecture
- **GPS accuracy** in crowded areas → Multiple location verification methods
- **Data quality** issues → Multi-source verification and community validation

### Business Risks
- **User adoption** challenges → Strong pre-launch marketing and partnerships
- **Token system** complexity → Simple, intuitive earning mechanisms
- **Seasonal usage** patterns → Expansion to other Portuguese festivals and events

### Regulatory Risks
- **Data privacy** compliance → GDPR-compliant data handling
- **Blockchain regulation** → Lightweight token system with clear utility purpose
- **Municipal cooperation** → Early engagement with local authorities

## Success Metrics & KPIs

### User Engagement
- **Daily Active Users** during festival periods
- **Session duration** and feature usage patterns
- **Contribution rate** (users submitting toilet data)
- **Premium conversion rate** from free to paid users

### Data Quality
- **Location accuracy** verification rates
- **Community validation** participation
- **Data freshness** and update frequency
- **Coverage completeness** across festival areas

### Business Performance
- **Revenue targets** from premium subscriptions
- **Partnership agreements** secured with local businesses
- **Token ecosystem** activity and user participation
- **User satisfaction** scores and retention rates

## Future Roadmap

### Phase 2 Features (Year 2)
- **Expansion to additional Portuguese festivals** (Festa de São João, Festa de Santo António)
- **Real-time crowding data** integration
- **Social features** (friend finding, group navigation)
- **Smart city integration** with municipal systems

### Long-term Vision (3-5 years)
- **European festival expansion** (similar events in Spain, Italy, France)
- **Municipal partnerships** for permanent toilet infrastructure improvement
- **Public health insights** from anonymized usage data
- **Accessibility advocacy** platform for urban planning