# Santos Populares Toilet App - Development Guidelines

## Philosophy

### Core Beliefs

- **Festival-ready over feature-complete** - Robust core functionality beats complex features
- **Offline-first over real-time complexity** - Network resilience is critical for festival crowds
- **User contribution flow over perfect data** - Enable community building through simple interactions
- **Mobile performance over desktop features** - Optimize for battery life and slow connections

### Mobile-First Simplicity Means

- Single-purpose screens with clear CTAs
- Minimal network requests with aggressive caching
- Touch-friendly UI with accessibility built-in
- Progressive enhancement from offline baseline

## Process

### 1. Planning & Staging

Break complex work into 3-5 stages focused on user journeys. Document in `IMPLEMENTATION_PLAN.md`:

```markdown
## Stage N: [User Journey Focus]
**Goal**: [Specific user capability delivered]
**Success Criteria**: [User can complete X action]
**Tests**: [User journey tests + unit tests]
**Offline Requirements**: [What works without network]
**Performance Target**: [Load time/battery impact]
**Status**: [Not Started|In Progress|Complete]
```

### 2. Implementation Flow

1. **Study existing patterns** - Find similar mobile/offline implementations
2. **Test user journey** - Write integration test first (red)
3. **Build offline-first** - Local data/cache implementation
4. **Add network sync** - Background sync when available
5. **Optimize performance** - Battery and memory usage
6. **Commit incrementally** - Each commit should be deployable

### 3. When Stuck (After 3 Attempts)

**CRITICAL**: Maximum 3 attempts per issue, then STOP.

1. **Document what failed**:
   - Specific error messages with device/OS info
   - Network conditions when issue occurred
   - Performance impact or battery drain
   - User journey disruption

2. **Research mobile-specific alternatives**:
   - Check React Native/Flutter best practices
   - Find offline-first implementations
   - Look for festival/event app patterns
   - Consider progressive web app approaches

3. **Question mobile assumptions**:
   - Is this too complex for mobile?
   - Can this work without network?
   - Will this drain battery significantly?
   - Does this work on older devices?

4. **Try simpler mobile approach**:
   - Remove network dependency
   - Use device storage instead of external API
   - Simplify UI to single action
   - Consider web app fallback

## Technical Standards

### Mobile Architecture Principles

- **Offline-first data flow** - All features work without network
- **Progressive sync** - Background updates when network available
- **Component isolation** - Each screen/feature is self-contained
- **Device capability detection** - Graceful degradation for older devices

### Performance Requirements

- **App launch**: < 3 seconds on 3-year-old devices
- **Map rendering**: < 2 seconds for festival areas
- **Offline data**: Complete festival area cached < 50MB
- **Battery impact**: < 5% drain per hour of active use
- **Memory usage**: < 200MB peak usage

### Code Quality Standards

- **Every commit must**:
  - Build and run on both iOS and Android
  - Pass all automated tests
  - Work in airplane mode (offline)
  - Include performance regression checks
  - Follow mobile accessibility guidelines

- **Before committing**:
  - Test on physical device (not just simulator)
  - Verify offline functionality
  - Check battery usage impact
  - Ensure smooth animations (60fps)

### Blockchain Integration Standards

- **Token operations must**:
  - Work offline with queue-and-sync pattern
  - Have clear user feedback for pending states
  - Include proper error handling for failed transactions
  - Maintain user balance consistency

- **Security requirements**:
  - Never store private keys in app storage
  - Use secure enclave/keystore for sensitive data
  - Validate all blockchain data locally
  - Implement proper transaction signing

## Decision Framework

When multiple approaches exist for mobile development:

1. **Offline capability** - Does this work without network?
2. **Performance impact** - Battery, memory, and speed implications
3. **User experience** - Is this intuitive on mobile?
4. **Cross-platform consistency** - Works same on iOS/Android?
5. **Festival conditions** - Handles crowded networks and low battery?

## Project Integration

### Learning the Mobile Patterns

- Study existing offline-first React Native/Flutter apps
- Find 3 similar location-based mobile apps
- Identify common mobile navigation patterns
- Review app store guidelines for both platforms

### Technology Stack Adherence

- **Mobile Framework**: React Native or Flutter (follow chosen stack)
- **Offline Storage**: SQLite with proper migrations
- **Maps**: MapBox SDK with offline tile caching
- **Blockchain**: Lightweight SDK with queue-and-sync
- **State Management**: Redux/MobX with persistence
- **Testing**: Jest + Detox for e2e mobile testing

### Data Synchronization Patterns

```typescript
// Always follow this pattern for network operations
interface SyncOperation {
  executeOffline(): LocalResult;
  syncWhenOnline(): Promise<RemoteResult>;
  handleConflicts(local: LocalResult, remote: RemoteResult): ResolvedResult;
}
```

## Quality Gates

### Definition of Done

- [ ] Works completely offline (no network errors)
- [ ] Tested on both iOS and Android devices
- [ ] Performance meets targets (load time, battery, memory)
- [ ] Blockchain operations queue properly when offline
- [ ] Accessibility tested with screen readers
- [ ] Maps load and navigate without network
- [ ] User contributions save locally and sync later
- [ ] App store compliance verified

### Mobile-Specific Testing

- **Device testing**: Test on 3+ year old devices
- **Network conditions**: Airplane mode, slow 3G, WiFi switching
- **Battery testing**: Monitor power consumption during typical use
- **Storage testing**: Verify app works with limited device storage
- **Accessibility**: Test with VoiceOver/TalkBack enabled

### Festival Scenario Testing

- **High-density usage**: Simulate 1000+ users in small area
- **Network congestion**: Test with artificial network delays/failures
- **GPS accuracy**: Test in urban canyon scenarios (downtown Lisbon)
- **Concurrent operations**: Multiple users adding toilets simultaneously

## Important Mobile Reminders

**NEVER**:
- Assume network availability in any feature
- Ignore battery usage implications
- Skip testing on real devices
- Store sensitive data in plain text
- Block UI thread with heavy operations

**ALWAYS**:
- Cache essential data locally
- Provide offline feedback to users
- Test with poor network conditions
- Follow platform-specific UI guidelines
- Optimize for touch interaction

## Festival-Specific Considerations

### Crowd Management
- Expect 50x normal network latency during peak festival times
- Plan for GPS accuracy issues in dense crowds
- Design for one-handed operation while walking
- Consider users with limited Portuguese language skills

### Data Strategy
- Pre-load all festival area data before events
- Cache toilet photos locally to reduce network usage
- Queue all user contributions for batch sync
- Prioritize critical updates (accessibility info) over nice-to-haves

### User Context
- Design for users who are tired, possibly intoxicated
- Large touch targets for outdoor glare conditions
- Simple navigation for users unfamiliar with the area
- Quick access to essential functions (nearest toilet, directions)