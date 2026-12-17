# swipe-to-gift
Swipe-based gift discovery, adaptive Bayesian recommendations and price-free Gift Link | UC Berkeley × Walmart Case Competition
# Swipe to Gift

**Aisle 10 · Team 10 | UC Berkeley × Walmart Case Competition | December 2026**

An interactive gift-discovery concept that helps shoppers move from “I don't know what to buy” to a short, personalized list of candidates—and lets the recipient choose without seeing prices.

## Project overview

Gift shopping often starts with knowledge of the person, rather than a particular product. Search overload, uncertainty about the recipient's tastes, spending limits and delivery deadlines can all make the decision difficult. Swipe to Gift proposes a recipient-first shopping journey that learns from explicit feedback instead of requiring the giver to repeatedly search and filter.

The competition deck reports that 40% of surveyed shoppers cited not knowing what to buy as a major hurdle, 74% had received a gift they disliked, and 27% worried about shipping delays (SurveyMonkey holiday survey, November 2025, n=1,679 U.S. adults; as cited in the deck). These are reported research figures, not measurements from this prototype.

## Repository contents

| File | Description |
| --- | --- |
| [index.html](index.html) | Original exported interactive Claude prototype, including the UI, sample catalog and client-side recommendation logic |
| [presentation.pptx](presentation.pptx) | Original 35-slide competition deck, including customer research, demo, recommendation experiment, strategy, feasibility, privacy and pilot plan |
| README.md | Project context, technical documentation and instructions |

## Try the prototype

1. Clone or download this repository.
2. Open `index.html` in a modern browser, or start a local web server:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.
4. Select Mom or add a recipient, then enter interests, budget, ZIP code, occasion and deadline.
5. Swipe left to pass, right to like, or up to add to cart. You can also use the arrow keys.
6. Compare the Top 3, refine the recommendations, or send the simulated Gift Link and switch to the recipient phone.
7. Choose a gift, personalize the note and review the simulated checkout.

There is no build process or backend required. The prototype uses HTML, CSS and vanilla JavaScript, embedded product illustrations and an optional Google Fonts stylesheet. No live retailer account, payment or API credentials are needed.

[Original interactive artifact](https://claude.ai/artifact/T5u6nywxwTWV2zWVuWKXKT)

## Experience design

| Stage | What happens |
| --- | --- |
| Tell | Capture recipient interests, occasion, price range and delivery deadline. |
| Swipe | Discover a small deck of products; preferences adapt to likes, passes and cart actions. |
| Decide | Compare three recommendations, with value, ratings, reasons and estimated delivery. |
| Gift Link | Share a simulated price-free shortlist with the recipient, who can choose a favorite. |
| Personalize | Edit a templated greeting in a warm, funny or short tone. |
| Checkout | Review a mock order, wrapping, gift receipt and delivery. |
| Remember | Demonstrate consent-based personalization and gift history concepts. |

The side-by-side giver and recipient screens demonstrate the collaboration loop. A “Behind the card” panel exposes the recommendation signals, changing preference beliefs, and eligibility filters.

## Recommendation architecture

```mermaid
flowchart LR
    A[Recipient profile and constraints] --> B[Eligible sample catalog]
    B --> C[Initial Gift Score]
    C --> D[Swipe deck]
    D --> E[Like / pass / cart feedback]
    E --> F[Bayesian category preferences]
    F --> D
    F --> G[Top 3 ranked picks]
    G --> H[Gift Link or direct selection]
    H --> I[Personalize and mock checkout]
```

### Interactive HTML implementation

- **Catalog:** 30 sample products tagged across gardening, coffee, reading, cooking, home, wellness, tech and games.
- **Eligibility:** Price range and simulated delivery ETA; catalog data and availability are illustrative.
- **Initial scoring:** 35% interest match, 25% quality, 15% trend, 15% value, 10% giftability, with optional refinement adjustments.
- **Learning:** Each category starts with a Beta(1,1) belief. Likes add one positive observation, cart actions add two, and passes add one negative observation. A seeded pseudo-random sampler supports Thompson-style exploration.
- **Adaptive ranking:** The learned preference contribution grows by 0.08 per swipe, capped at 0.60. Previously seen products are excluded from the swipe deck, and final ranking uses posterior means rather than random samples. Liked items are prioritized in the initial shortlist, excluding products already in the cart.
- **Execution:** State and interaction logic run in the browser. The gift link, recipient phone, product inventory, messages and checkout are a simulation—not production services.

### Separate notebook experiment described in the deck

The presentation documents a separate recommendation experiment using 2,074 curated products from public e-commerce metadata, 1,536-dimensional embeddings and cosine similarity. That experiment uses 70% interest relevance, 15% product quality, 10% value and 5% popularity, followed by Beta-Bernoulli learning with a Beta(2,2) prior. These parameters are **not** the same as the exported HTML.

| Category | Initial estimated preference | After 10 scripted swipes |
| --- | ---: | ---: |
| Gardening | 0.50 | 0.75 |
| Coffee | 0.50 | 0.38 |
| Reading | 0.50 | 0.67 |

The deck reports a gardening score increase of five points and a coffee score decrease of 2.5 points, with a coffee maker dropping from rank 3 to 5. This illustrates adaptive re-ranking, not measured gains in accuracy or conversion. The referenced notebook and dataset are not included in this repository.

## Business strategy and pilot

The concept is designed to complement Walmart's existing gifting and fulfillment experience, not replace it. A proposed integration would use existing product catalog, inventory, cart and fulfillment services, subject to internal access, privacy, security and integration reviews.

- **Pilot:** Four-week randomized A/B test against the existing gift shopping experience.
- **Primary measure:** Gift purchases per eligible session.
- **Guardrails:** Gift return rate and on-time delivery.
- **Illustrative economics:** 100,000 eligible sessions × 0.5 percentage-point conversion increase × $40 average order value = $20,000 incremental gross sales. This is a hypothetical scenario, not measured incremental profit or lift.
- **Roadmap:** Core swipe experience and ranking; collaborative gifting, saved profiles and consent; then substitution and aggregated assortment insights.

## Privacy and limitations

Guest, Basic and Full modes illustrate different personalization choices. In production, recipient links should be secure, expiring, revocable and limited to a price-free shortlist, without exposing budgets, payment details or addresses. Persistent recipient data and gifting history would require appropriate consent and controls.

This is a class case-competition concept, not an official Walmart product or a live integration. Catalog, prices, stock, delivery timing, Gift Link, checkout and order confirmation are simulated. No real orders are placed. The original deck contains the research sources and assumptions; its claims have not been independently revalidated for this repository.

## Team — Aisle 10

Samantha Chen · Yutong Tang · Theresia Wangke · Chloie Chen · Cynthia Cui · Shivam Bhatt · Wenxin Wang · Bo Xu

Credits follow the original presentation. No separate open-source license is asserted.
