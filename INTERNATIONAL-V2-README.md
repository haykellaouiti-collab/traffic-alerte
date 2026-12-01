# Trafic Alerte — International V2

## Added in this build
- New interactive trip-cost calculator (distance, average consumption, fuel price, currency formatting).
- Educational stopping-distance estimator with reaction-time and road-condition inputs.
- Pre-trip checklist and methodology/limitations section.
- Full authored interface translations for French, English, Spanish and Arabic (RTL).
- Homepage entry point to the tools hub.
- Corrected wording that could imply real-time traffic feeds where the route provider only supplies route estimates.

## Before publishing
1. Set the real canonical domain in the tool page and generate a sitemap with fully qualified URLs.
2. Create separate indexable language URLs with complete translated content before adding reciprocal `hreflang` annotations. This build's language selector translates the tool interface but does not create separate crawlable URLs for each language.
3. Verify every external map/routing provider's terms, attribution, rate limits and privacy implications.
4. Test keyboard navigation, mobile layouts, calculator edge cases and RTL rendering.
5. Replace the placeholder/old sitemap with real URLs; submit the sitemap in Search Console.
6. Verify the AdSense publisher ID in ads.txt belongs to the site owner and add a Google-certified CMP where required.

## Important accuracy note
The stopping-distance calculator is an educational approximation, not a safety device. Route estimates are not labelled as live traffic unless a real traffic data provider is integrated. No SEO or AdSense approval or traffic volume is guaranteed.
