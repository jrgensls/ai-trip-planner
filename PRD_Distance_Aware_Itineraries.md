# PRD: Distance-Aware Itinerary Planning

**Author:** Product Team | **Status:** Draft | **Last Updated:** October 15, 2025  
**Target Release:** Q1 2026 | **Priority:** P0

---

## Problem Statement

Users receive itineraries that are **geographically impractical**. Our current system suggests activities without considering travel distances, resulting in plans where locations are too far apart. This leads to:
- **Lost time:** Users spend 2-4 hours daily in transit instead of experiencing destinations
- **Plan abandonment:** 34% of users report scrapping AI-generated plans due to logistics
- **Trust erosion:** Users question AI recommendations when they discover impossible schedules

**Impact:** We're solving the right problem (itinerary creation) but missing a critical constraint (physical feasibility).

---

## Goals & Success Metrics

**Primary Goal:** Increase itinerary adoption rate from 52% to 75% by making plans logistically feasible.

**Success Metrics (90-day post-launch):**
- **Adoption:** 75% of users follow generated itineraries (baseline: 52%)
- **Satisfaction:** NPS +15 points on "plan practicality" question
- **Engagement:** 40% of users interact with distance preferences (indicates value)
- **Retention:** 20% increase in return usage within 30 days

---

## User Stories

**As a traveler**, I want to specify how much I'm willing to travel each day, so my itinerary fits my energy level and travel style.

**As a family with children**, I need to see transit times between locations upfront, so I can plan around nap schedules and avoid meltdowns.

**As a business traveler**, I want compact itineraries that minimize commute time, so I maximize productivity in limited trip duration.

---

## Core Features (MVP)

### 1. Travel Distance Preference Selector
**Input:** User selects their daily travel tolerance when creating a trip.
- **Compact** (≤5km radius): Stay in one neighborhood, walking-focused
- **Moderate** (5-15km): 2-3 neighborhoods, mix of walking + short transit
- **Explorer** (15-30km): City-wide coverage, comfortable with longer commutes
- **Default:** Moderate (if user doesn't specify)

**UI:** Radio buttons or segmented control in the trip planning form, positioned after "Interests" field.

### 2. Distance & Time Display in Itinerary
**Output:** Show logistics between each activity transition.

**Format:**
```
Day 1
9:00 AM - Tokyo Tower (Minato)
  ↓ 3.2 km • 12 min by subway • 18 min walking
11:30 AM - Senso-ji Temple (Asakusa)
  ↓ 5.1 km • 20 min by train
2:00 PM - Meiji Shrine (Shibuya)
```

**Display:** Distance (km), estimated time, suggested transport mode.

### 3. Smart Agent Optimization
**Backend:** Agents incorporate distance constraints when selecting activities.
- **Research Agent:** Provides neighborhood clustering data
- **Local Agent:** Retrieves activities filtered by geographic proximity
- **New: Logistics Agent:** Validates itinerary feasibility, suggests route optimizations
- **Itinerary Agent:** Synthesizes with distance as a primary constraint

---

## Technical Architecture

### Agent Modifications

**New Agent: `logistics_agent()`**
- **Tools:** `calculate_distance()`, `get_transit_options()`, `optimize_route()`
- **Inputs:** List of activities + user's distance preference
- **Outputs:** Validated sequence with distance/time annotations, route optimizations

**Updated: `local_agent()`**
- **Enhancement:** RAG retrieval includes geolocation metadata (lat/long)
- **Filter:** Only retrieve activities within user's distance preference from prior locations

**Graph Structure:** Add Logistics Agent parallel to existing agents, converge before Itinerary Agent.

### New Tools

```python
@tool
def calculate_distance(from_location: str, to_location: str) -> Dict:
    """Returns distance (km), time estimates (walk/transit/drive), coordinates."""
    # Integration: Google Maps Distance Matrix API or Mapbox

@tool
def optimize_route(locations: List[str], preference: str) -> List[str]:
    """Reorders locations to minimize total travel distance/time."""
    # Algorithm: Nearest-neighbor heuristic with distance preference weights

@tool  
def get_transit_options(from_loc: str, to_loc: str) -> str:
    """Returns best transit mode (walk/subway/bus/taxi) with time estimate."""
```

### Data Requirements
- **local_guides.json:** Add `latitude`, `longitude`, `neighborhood` fields to each entry
- **External APIs:** Google Maps Distance Matrix API (25,000 free requests/month)

---

## User Experience Flow

1. **Trip Form:** User sees new "Travel Pace" selector (Compact/Moderate/Explorer)
2. **Planning:** Backend agents optimize for distance + existing criteria (interests, budget)
3. **Itinerary Output:** Each activity shows distance/time to next location with transit icon
4. **Visual Polish:** Map view showing daily route (future enhancement, not MVP)

---

## Out of Scope (V1)

- Real-time traffic/delay predictions
- Multi-modal routing (train + bus combinations)
- Interactive map UI (text-only distances in MVP)
- User ability to manually reorder activities
- Offline/saved itineraries with distance recalculations

---

## Dependencies & Risks

**Dependencies:**
- Google Maps Distance Matrix API access (cost: ~$5/1000 requests beyond free tier)
- Geolocation data for existing 540+ local guides (data cleanup: ~8 hours)

**Risks:**
- **API Rate Limits:** Mitigate with caching common routes, fallback to estimated distances
- **Latency:** Distance calculations add 1-2s per itinerary. Accept for MVP, optimize later with parallel API calls
- **Data Quality:** Inaccurate coordinates = bad routes. Validate top 50 cities manually before launch

**Open Questions:**
- Do we support multiple distance preferences per day (e.g., compact morning, explorer afternoon)?
- How do we handle edge cases (island destinations, car-only regions)?

---

## Launch Plan

**Phase 1 (Weeks 1-2):** Add geolocation to local_guides.json, integrate Distance Matrix API  
**Phase 2 (Weeks 3-4):** Build Logistics Agent, update Local Agent filtering  
**Phase 3 (Week 5):** UI updates (distance selector + output formatting)  
**Phase 4 (Week 6):** Beta test with 50 users, iterate based on feedback  
**Phase 5 (Week 7):** GA launch, monitor metrics, optimize performance

---

## Appendix: Competitive Analysis

- **Google Travel:** Shows distances but no preference controls (one-size-fits-all)
- **TripIt:** Manual entry only, no AI optimization
- **Wanderlog:** Has map view but doesn't optimize route based on user preferences

**Our Differentiation:** AI-powered + user-controlled distance constraints = best of both worlds.

