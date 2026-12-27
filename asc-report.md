# SUBMIT LOG
- version 1.0.0 PREPARE_FOR_SUBMISSION
- build 11 VALID not expired
- reusing review submission 80846605-f30b-4283-a243-a6094a50fb90 READY_FOR_REVIEW
- version added to submission: 201
  !! POST /v1/inAppPurchaseSubmissions -> 409 The provided entity includes a relationship with an invalid value: InAppPurchase 6846734264 has no pending version for submission
- IAP fs_coins_2500 submitted with version: 409 {"errors": [{"id": "b159eefa-563d-46a8-8f1b-4eb21a304d11", "status": "409", "code": "ENTITY_ERROR.RELATIONSHIP.INVALID", "title": "The provided entity includes a relationship with an invalid value", "detail": "InAppPurchase 6846734264 has no pending version for submission", "source": {"pointer": "/data/relationships/inAppPurchases"}}]}
  !! POST /v1/inAppPurchaseSubmissions -> 409 The provided entity includes a relationship with an invalid value: InAppPurchase 6846734233 has no pending version for submission
- IAP fs_coins_600 submitted with version: 409 {"errors": [{"id": "cd51321e-ab06-459e-9450-63a586dceb05", "status": "409", "code": "ENTITY_ERROR.RELATIONSHIP.INVALID", "title": "The provided entity includes a relationship with an invalid value", "detail": "InAppPurchase 6846734233 has no pending version for submission", "source": {"pointer": "/data/relationships/inAppPurchases"}}]}
  !! POST /v1/inAppPurchaseSubmissions -> 409 The provided entity includes a relationship with an invalid value: InAppPurchase 6846733054 has no pending version for submission
- IAP fs_remove_ads submitted with version: 409 {"errors": [{"id": "102a1483-21ea-433c-96c5-6a06c6a68213", "status": "409", "code": "ENTITY_ERROR.RELATIONSHIP.INVALID", "title": "The provided entity includes a relationship with an invalid value", "detail": "InAppPurchase 6846733054 has no pending version for submission", "source": {"pointer": "/data/relationships/inAppPurchases"}}]}
  !! POST /v1/inAppPurchaseSubmissions -> 409 The provided entity includes a relationship with an invalid value: InAppPurchase 6846734247 has no pending version for submission
- IAP fs_scraper_pack submitted with version: 409 {"errors": [{"id": "23924801-1c8d-4dbd-9c06-d8931497ba2e", "status": "409", "code": "ENTITY_ERROR.RELATIONSHIP.INVALID", "title": "The provided entity includes a relationship with an invalid value", "detail": "InAppPurchase 6846734247 has no pending version for submission", "source": {"pointer": "/data/relationships/inAppPurchases"}}]}
- SUBMITTED FOR APP REVIEW: 200 
- submission now: {"platform": "IOS", "submittedDate": "2026-12-27T00:10:49.913Z", "state": "WAITING_FOR_REVIEW"}
# END SUBMIT
# App Store Connect report: Frost Swipe (6841434505)  mode=submit  2026-12-27 00:10 UTC
## App
{
 "accessibilityUrl": null,
 "name": "Frost Swipe: Scrape & Reveal",
 "bundleId": "com.halfgridgames.frostswipe",
 "sku": "frostswipe",
 "primaryLocale": "en-GB",
 "isOrEverWasMadeForKids": false,
 "subscriptionStatusUrl": null,
 "subscriptionStatusUrlVersion": null,
 "subscriptionStatusUrlForSandbox": null,
 "subscriptionStatusUrlVersionForSandbox": null,
 "contentRightsDeclaration": "DOES_NOT_USE_THIRD_PARTY_CONTENT",
 "streamlinedPurchasingEnabled": true,
 "groupPurchaseInvitationMode": "APPLE_HOSTED"
}
## App infos
{
 "id": "2e5ea1c3-0519-4932-bbda-7a42f3f4c577",
 "appStoreState": "WAITING_FOR_REVIEW",
 "state": "WAITING_FOR_REVIEW",
 "appStoreAgeRating": "FOUR_PLUS",
 "australiaAgeRating": null,
 "brazilAgeRating": "L",
 "brazilAgeRatingV2": "SELF_RATED_L",
 "franceAgeRating": null,
 "koreaAgeRating": "ALL",
 "rels": {
  "primaryCategory": "GAMES",
  "primarySubcategoryOne": "GAMES_CASUAL",
  "primarySubcategoryTwo": null,
  "secondaryCategory": null,
  "secondarySubcategoryOne": null,
  "secondarySubcategoryTwo": null
 }
}
  infoLoc cc34cee8-6e15-4053-8b31-3457a1432ea0 {"locale": "en-GB", "name": "Frost Swipe: Scrape & Reveal", "subtitle": "Clear the ice in five swipes", "privacyPolicyUrl": "https://halfgridgames-ai.github.io/privacy.html", "privacyChoicesUrl": null, "privacyPolicyText": null}
  ageRating 2e5ea1c3-0519-4932-bbda-7a42f3f4c577 {"advertising": true, "alcoholTobaccoOrDrugUseOrReferences": "NONE", "contests": "NONE", "datingAndRelationships": false, "gambling": false, "gamblingSimulated": "NONE", "gunsOrOtherWeapons": "NONE", "healthOrWellnessTopics": false, "kidsAgeBand": null, "lootBox": false, "medicalOrTreatmentInformation": "NONE", "messagingAndChat": false, "parentalControls": false, "profanityOrCrudeHumor": "NONE", "ageAssurance": false, "sexualContentGraphicAndNudity": "NONE", "sexualContentOrNudity": "NONE", "sharedLocation": false, "socialMedia": false, "socialMediaAgeRestricted": false, "horrorOrFearThemes": "NONE", "matureOrSuggestiveThemes": "NONE", "unrestrictedWebAccess": false, "userGeneratedContent": false, "violenceCartoonOrFantasy": "NONE", "violenceRealisticProlongedGraphicOrSadistic": "NONE", "violenceRealistic": "NONE", "ageRatingOverride": "NONE", "ageRatingOverrideV2": "NONE", "koreaAgeRatingOverride": "NONE", "gracRatingClassificationNumber": null, "developerAgeRatingInfoUrl": null}
## Versions
{"id": "a345e335-1b52-418c-b741-494011e14b26", "platform": "IOS", "versionString": "1.0.0", "appStoreState": "WAITING_FOR_REVIEW", "appVersionState": "WAITING_FOR_REVIEW", "copyright": "2026 Half Grid Games", "reviewType": "APP_STORE", "releaseType": "AFTER_APPROVAL", "earliestReleaseDate": null, "usesIdfa": null, "downloadable": true, "createdDate": "2026-12-01T03:18:36-08:00"}
  build: {"id": "b6cc4c4c-d8b5-4fcf-8455-12d65386b99b", "version": "11", "processingState": "VALID", "uploadedDate": "2026-12-13T05:27:12-08:00"}
  versionLoc 4e52090a-2c64-411c-9be1-fb6c6a144a09 {"description": "Brr! The windows have frozen over. Grab your scraper and clear the glass, but ca", "locale": "en-GB", "keywords": "frost,ice,scraper,window,winter,satisfying,asmr,snow,relaxing,clean,wipe,fog,puzzle,cozy,casual", "marketingUrl": null, "promotionalText": "Winter is here! Scrape frozen windows clear in five swipes and find what's hidden underneath.", "supportUrl": "https://halfgridgames-ai.github.io/", "whatsNew": null}
    shots APP_IPAD_PRO_3GEN_129 6
    shots APP_IPHONE_67 6
  reviewDetail: {"id": "781aafd2-7198-43a6-9c10-cc2fe35c6ded", "contactFirstName": "Joseph", "contactLastName": "Burgess", "contactPhone": "+447404611085", "contactEmail": "halfgridgames@gmail.com", "demoAccountName": null, "demoAccountPassword": null, "demoAccountRequired": false, "notes": "Frost Swipe is a free, offline frost-scraping casual game for all ages. No account or login is needed.\n\nHow to play: drag a finger across the frozen window to scrape it. Each drag is one swipe and you get five. Clear enough of the glass to pass the level and more for three stars. Level 1 shows a short tutorial.\n\nExternal services: Google AdMob for ads (max content rating PG; interstitials only between levels from level 12, at least 100 seconds apart; optional rewarded videos), the Google UMP consent form and Apple's App Tracking Transparency prompt shown after the first finished level, and Apple in-app purchases (Shop on the home screen; Restore purchases is in the shop). No account or login. Progress is stored only on the device. No regional differences. All art and sounds were made for this game."}
## Builds
{"id": "9de35ede-47ba-4fee-82df-68bc670d253a", "short": "1.0.0", "version": "21", "processingState": "VALID", "uploadedDate": "2026-12-26T15:33:12-08:00", "expired": false, "usesNonExemptEncryption": false}
{"id": "10f3d4b4-c864-4e42-a489-532d34961c78", "short": "1.0.0", "version": "17", "processingState": "VALID", "uploadedDate": "2026-12-13T05:44:42-08:00", "expired": false, "usesNonExemptEncryption": false}
{"id": "b6cc4c4c-d8b5-4fcf-8455-12d65386b99b", "short": "1.0.0", "version": "11", "processingState": "VALID", "uploadedDate": "2026-12-13T05:27:12-08:00", "expired": false, "usesNonExemptEncryption": false}
{"id": "98879b87-4ae1-4470-ae70-79831bd45305", "short": "1.0.0", "version": "8", "processingState": "VALID", "uploadedDate": "2026-12-01T03:36:51-08:00", "expired": true, "usesNonExemptEncryption": false}
## Pricing / availability
priceSchedule: {"base": "GBR", "manual": 1}
availability: {"id": "6841434505", "availableInNewTerritories": true}
  territories available: 174 of 175
## In-app purchases
{"id": "6846734264", "productId": "fs_coins_2500", "name": "2,500 coins", "inAppPurchaseType": "CONSUMABLE", "state": "WAITING_FOR_REVIEW"}
{"id": "6846734233", "productId": "fs_coins_600", "name": "600 coins", "inAppPurchaseType": "CONSUMABLE", "state": "WAITING_FOR_REVIEW"}
{"id": "6846733054", "productId": "fs_remove_ads", "name": "Remove ads", "inAppPurchaseType": "NON_CONSUMABLE", "state": "WAITING_FOR_REVIEW"}
{"id": "6846734247", "productId": "fs_scraper_pack", "name": "Scraper pack", "inAppPurchaseType": "NON_CONSUMABLE", "state": "WAITING_FOR_REVIEW"}
## TestFlight groups
{"id": "baae3ab8-4fd8-447d-b66c-b85cde3dff13", "name": "Public link", "isInternalGroup": false, "publicLinkEnabled": true, "publicLink": "https://testflight.apple.com/join/DdVTs5KJ", "publicLinkLimit": 10}
  builds: ['17', '11']
  betaDetail 9de35ede-47ba-4fee-82df-68bc670d253a {"autoNotifyEnabled": true, "internalBuildState": "READY_FOR_BETA_TESTING", "externalBuildState": "READY_FOR_BETA_SUBMISSION"}
  betaDetail 10f3d4b4-c864-4e42-a489-532d34961c78 {"autoNotifyEnabled": true, "internalBuildState": "READY_FOR_BETA_TESTING", "externalBuildState": "READY_FOR_BETA_SUBMISSION"}
  betaDetail b6cc4c4c-d8b5-4fcf-8455-12d65386b99b {"autoNotifyEnabled": true, "internalBuildState": "READY_FOR_BETA_TESTING", "externalBuildState": "READY_FOR_BETA_SUBMISSION"}
## Review submissions
{"id": "80846605-f30b-4283-a243-a6094a50fb90", "platform": "IOS", "submittedDate": "2026-12-27T00:10:49.913Z", "state": "WAITING_FOR_REVIEW"}
