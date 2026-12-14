## MIEL  
## PRODUCT REQUIREMENTS DOCUMENT (PRD)  
**MVP VERSION 1.2**  
**Brand:** MIEL **Tagline:** The Art of Thoughtful Indulgence. **Brand Philosophy:** Food is a language of expression. **Product Type:** Premium contemporary food and indulgence e-commerce website **Document Status:** Updated MVP Requirements **Version:** 1.2  
   
⸻  
   
## 1. PRODUCT OVERVIEW  
MIEL is a contemporary food and indulgence brand built around the idea that food communicates emotions, celebrates relationships, creates memories and introduces people to new flavours.  
The website will serve as MIEL’s primary digital storefront, brand storytelling platform and order-request management system.  
It must combine:  
* A premium editorial visual experience.  
* Immersive, collection-specific interactions.  
* A functional product catalogue.  
* Custom order-request submission.  
* Order and payment management.  
* An administrative dashboard for the co-owners.  
The website should not feel like a generic bakery template or conventional online shop. It should communicate the personality of MIEL while remaining practical, accessible and easy to use.  
The website is initially designed as a web-based MVP. Future expansion should be possible without requiring the entire platform to be rebuilt.  
## 2. BRAND IDENTITY AND EXPERIENCES  
## 2.1 Brand Identity  
**Name:** MIEL **Tagline:** The Art of Thoughtful Indulgence. **Brand philosophy:** Food is a language of expression.  
**Visual direction**  
The visual identity should communicate European refinement, warmth, creativity and thoughtful indulgence.  
Preferred palette:  
* Deep espresso and chocolate brown.  
* Warm ivory and cream.  
* Honey amber.  
* Muted burgundy and wine.  
* Antique gold and champagne gold accents.  
Typography:  
* Elegant editorial serif for prominent headings.  
* Clean, contemporary sans-serif for body text, navigation and interface elements.  
Avoid:  
* Generic bakery templates.  
* Childish food illustrations.  
* Excessive pink.  
* Generic gold-script branding.  
* Overly decorative elements that compromise readability.  
## 2.2 The Four Brand Experiences  
MIEL’s products and experiences are organised into four collections.  
**A. Everyday Collection**  
Regular snacks, desserts and drinks intended for everyday enjoyment.  
Initial products:  
* Peanuts.  
* Chin-chin.  
* Zobo.  
* Tigernut milk.  
Additional products may be introduced as the business grows.  
Each product should display:  
* Product name.  
* Image.  
* Description.  
* Price.  
* Availability.  
* Relevant product information.  
* Order action.  
Availability labels:  
* Available.  
* Made to Order.  
* Preorder.  
* Limited Availability.  
* Temporarily Unavailable.  
* Sold Out.  
**B. Emotions in a Box**  
A made-to-order gifting experience built around emotions, occasions and personal messages.  
Possible themes include:  
* Love.  
* Comfort.  
* Appreciation.  
* Celebration.  
* Self-love.  
* Apology.  
* Thinking of You.  
The experience may include:  
* Emotion-inspired food and flavours.  
* Fruits and other selected ingredients.  
* Floral designs on the box lid.  
* A physical detachable plush teddy-bear charm.  
* A handwritten personalised note.  
* Drinks in selected package tiers.  
Customers submit a request describing the experience they want. MIEL reviews the request and provides a quotation.  
This is not an automatically confirmed purchase.  
**C. Ingredient Release**  
A periodic featured-ingredient experience.  
MIEL introduces an ingredient and develops a special product around it.  
The experience should communicate:  
* The featured ingredient.  
* Its origin or story.  
* Its culinary significance.  
* The creation developed around it.  
* Availability and ordering information.  
The initial direction may feature Nigerian and African ingredients.  
Only one active featured release is required for the MVP.  
**D. Custom Dessert Experience**  
A biweekly challenge-based experience.  
Customers participate in activities such as:  
* Trivia.  
* Puzzles.  
* Creative challenges.  
* Games.  
Selected participants receive an opportunity to customise a dessert using approved and tested options at a discounted price.  
The experience may also allow MIEL to feature successful creations and potentially add them to the menu, with the creator’s permission and appropriate credit.  
For the MVP:  
* Challenge information is displayed on the website.  
* Customers can submit entries.  
* MIEL selects participants manually.  
* No automated game engine, scoring or selection system is required.  
## 3. MVP OBJECTIVES  
The MVP must:  
1. Establish MIEL’s digital storefront.  
2. Communicate the brand’s identity and four experiences.  
3. Allow customers to browse products and availability.  
4. Allow customers to submit order requests.  
5. Support custom gifting requests.  
6. Support featured ingredient releases.  
7. Support challenge submissions.  
8. Give both co-owners administrative access.  
9. Allow MIEL to review, confirm, decline and manage orders.  
10. Support quotation management.  
11. Support bank transfers, manually verified payments and an optional online payment gateway.  
12. Generate and retain invoices and receipts.  
13. Support delivery and collection arrangements.  
14. Provide a premium, immersive and responsive browsing experience.  
## 4. USERS AND ACCESS  
## 4.1 Customer  
Customers must be able to:  
* Browse the website.  
* Explore the four collections.  
* View products and prices.  
* Check availability.  
* Submit order requests.  
* Request customised experiences.  
* Submit challenge entries.  
* Receive an order reference.  
* Receive acknowledgement of their submission.  
Customer accounts are not required for the MVP.  
Guest ordering must be supported.  
## 4.2 Administrators  
There are two co-owners.  
Each must have:  
* A separate login.  
* Their own credentials.  
* Full administrative permissions initially.  
They must not share one account.  
Both administrators should be able to perform the same authorised business-management actions.  
The person assisting with development is not automatically a business owner or administrator.  
## 5. WEBSITE STRUCTURE  
The website must include the following primary pages:  
1. Home.  
2. Shop.  
3. Emotions in a Box.  
4. Ingredient Release.  
5. Custom Dessert Experience.  
6. About & Contact.  
The homepage should introduce MIEL, communicate its philosophy and direct visitors to the four experiences.  
The Shop page should make the Everyday Collection easy to discover and browse.  
Each collection should have its own dedicated experience and interaction style.  
## 6. COLLECTION-SPECIFIC INTERACTION AND ANIMATION REQUIREMENTS  
This section establishes an important part of MIEL’s design identity.  
MIEL will combine luxury editorial design with immersive digital interactions.  
The four collections must not all use the same menu-reveal animation. Each collection should have a recognisable interaction that reflects its personality.  
The interactions must remain part of one cohesive brand identity.  
## 6.1 Everyday Collection — Book Flip  
**Selected interaction:** Book Flip.  
The Everyday Collection menu should behave like an elegant digital culinary journal or premium cookbook.  
Expected behaviour:  
* The menu opens like a book or editorial catalogue.  
* Customers can move between pages using page-turn interactions.  
* Categories and products are organised into pages or sections.  
* Product photography should be prominent.  
* Product names, descriptions, prices and availability must remain readable.  
* Customers can access product details and initiate an order without unnecessary navigation.  
The interaction should feel like browsing a beautifully designed cookbook, not opening a PDF document.  
Functional requirements:  
* Page navigation must work on desktop and mobile.  
* Customers must be able to navigate forwards and backwards.  
* A conventional navigation alternative must remain available.  
* Product ordering must not depend on successfully completing a page-turn animation.  
* Product information must remain accessible if animation is disabled.  
## 6.2 Emotions in a Box — Silk Page  
**Selected interaction:** Silk Page / Unwrapping Reveal.  
This collection should feel intimate, thoughtful and gift-like.  
The experience should visually suggest the unwrapping or unfolding of something special.  
Expected behaviour:  
* Sections and gifting experiences are revealed through soft, flowing transitions.  
* Content may appear as if a delicate fabric or wrapping is unfolding.  
* Emotion categories should receive elegant visual treatment.  
* Product and package information should appear clearly.  
* The custom-request form must remain straightforward to access.  
The interaction must support the emotional nature of the experience without making customers wait through unnecessary animations.  
## 6.3 Ingredient Release — Pour Scroll  
**Selected interaction:** Pour Scroll.  
This collection should use scrolling as part of the ingredient-discovery experience.  
Expected behaviour:  
* Scrolling reveals the featured ingredient and its story.  
* Liquid-inspired transitions connect sections.  
* The featured ingredient should be visually prominent.  
* The product developed around the ingredient should be revealed as part of the journey.  
* Availability, price and ordering information must be accessible.  
The liquid animation may take inspiration from honey, drinks or the featured ingredient.  
It should be possible to adapt the visual treatment to different featured ingredients without rebuilding the entire interaction.  
For the MVP, one active featured release is sufficient.  
## 6.4 Custom Dessert Experience — Interactive Reveal  
**Selected interaction:** Interactive Reveal.  
This collection should feel more playful and participatory than the other collections while remaining premium.  
Expected behaviour:  
* The current challenge receives a distinctive visual introduction.  
* Challenge instructions and participation details are revealed through interactive transitions.  
* Approved customisation options may be presented visually.  
* Customers can access the challenge submission form.  
* Selected creations may be displayed in a dedicated section.  
The interaction must not require an automated game or scoring system.  
Challenge submissions and participant selection remain manually managed by MIEL.  
## 6.5 Shared Design Language  
Although the interactions differ, all four collections must retain the same brand identity.  
Shared elements:  
* Typography system.  
* Colour palette.  
* Button styles.  
* Navigation conventions.  
* Product information hierarchy.  
* Photography direction.  
* Spacing and layout principles.  
* Responsive behaviour.  
The animations represent the personalities of the collections. MIEL remains the visual identity connecting them.  
## 6.6 Performance and Accessibility Requirements  
All interactions must:  
* Prioritise smooth performance.  
* Target approximately 60 FPS on capable devices.  
* Provide simplified or static alternatives on slower devices.  
* Respect the prefers-reduced-motion accessibility setting.  
* Avoid interfering with scrolling, clicking or navigation.  
* Keep text and controls readable.  
* Work on mobile devices.  
* Avoid unnecessary heavy animation libraries.  
* Preserve the underlying functionality if animations fail.  
Animations must enhance the experience, not become a barrier to shopping.  
The website must remain usable without animation.  
## 7. CUSTOMER FUNCTIONAL REQUIREMENTS  
## 7.1 Product Browsing  
Customers must be able to:  
* View product images.  
* Read product descriptions.  
* View prices.  
* View availability.  
* Browse categories.  
* Select quantities where applicable.  
* Access ordering actions.  
## 7.2 Standard Order Requests  
Customers must be able to submit:  
* Name.  
* Contact information.  
* Selected products.  
* Quantities.  
* Delivery or collection preference.  
* Requested date.  
* Delivery address where applicable.  
* Special instructions.  
* Preferred payment arrangement.  
Submission must generate a unique order reference.  
Submitting an order request does not automatically mean MIEL has accepted the order.  
## 7.3 Custom Gifting Requests  
The Emotions in a Box request form must collect:  
* Customer details.  
* Recipient details.  
* Emotion or occasion.  
* Requested date.  
* Personalised message.  
* Special instructions.  
* Delivery or collection preference.  
MIEL reviews the request and prepares a quotation.  
The customer must not be charged an automatically calculated custom-package price before MIEL reviews the request.  
## 7.4 Ingredient Release Requests  
Customers must be able to:  
* View the active featured ingredient.  
* Read its story.  
* View the featured product.  
* Check availability.  
* Submit an order or preorder request where applicable.  
## 7.5 Custom Dessert Challenge Submissions  
Customers must be able to:  
* View the current challenge.  
* Read participation instructions.  
* Submit an entry.  
* Provide required contact information.  
Selection is performed manually by MIEL.  
## 8. ORDER MANAGEMENT  
## 8.1 Order Journey  
1. Customer submits an order request.  
2. MIEL receives the request.  
3. MIEL reviews product availability, capacity, requested date and delivery arrangements.  
4. MIEL confirms or declines the request.  
5. Where applicable, MIEL prepares a quotation.  
6. Customer accepts or declines the quotation.  
7. Customer chooses an approved payment arrangement.  
8. MIEL records and verifies payment or approves pay-on-delivery.  
9. Preparation begins.  
10. MIEL updates the order status.  
11. Order is delivered or collected.  
12. Order is completed.  
## 8.2 Order Reference  
Every order must receive a unique reference.  
Format:  
```
MIEL-YYYY-XXXX

```
Example:  
```
MIEL-2026-0001

```
Requirements:  
* Generated on the backend/database side.  
* Unique.  
* Immutable.  
* Retained even if an order is declined or cancelled.  
## 8.3 Order Statuses  
The system must support:  
* REQUEST_RECEIVED  
* AWAITING_CONFIRMATION  
* CONFIRMED  
* DECLINED  
* AWAITING_QUOTATION_ACCEPTANCE  
* AWAITING_PAYMENT  
* PAYMENT_CONFIRMED  
* PREPARING  
* READY  
* OUT_FOR_DELIVERY  
* DELIVERED  
* COMPLETED  
* CANCELLED  
Status changes must be recorded in order history.  
## 9. QUOTATION MANAGEMENT  
Administrators must be able to:  
* Create quotations.  
* Add or modify item prices.  
* Add delivery fees.  
* Apply discounts where appropriate.  
* Calculate the final amount payable.  
* Record customer acceptance.  
* Record customer rejection.  
* Create revised quotations.  
Previous quotation versions must be retained.  
A revised quotation must not silently overwrite an earlier version.  
Customer acceptance may be recorded manually after the customer confirms through an agreed communication channel.  
## 10. PAYMENTS  
The MVP should support:  
## 10.1 Bank Transfer  
* Customer receives payment instructions.  
* Customer makes a transfer.  
* MIEL verifies the payment manually.  
* Administrator records the amount received.  
* Payment status is updated.  
## 10.2 Online Payment  
An online payment gateway may be integrated.  
If implemented:  
* Payment verification must occur server-side.  
* The system must not trust frontend payment-success messages alone.  
* Payment records must be linked to the relevant order.  
The gateway may be deferred if it creates unnecessary complexity for launch.  
## 10.3 Pay-on-Delivery  
Pay-on-delivery is allowed only when MIEL approves it.  
The order must not be marked as paid until the payment has actually been received and verified.  
## 10.4 Payment Records  
Payment records must include:  
* Order reference.  
* Amount.  
* Payment method.  
* Payment status.  
* Transaction reference where applicable.  
* Date received.  
* Verification details.  
Partial payments and outstanding balances should be represented accurately.  
## 11. INVOICES AND RECEIPTS  
The system must generate financial documents according to MIEL’s approved business rule:  
* Small payments: issue a receipt.  
* Large payments: issue an invoice.  
The actual monetary threshold must be configurable by an authorised administrator. No fixed threshold should be hard-coded before the owners determine it.  
## 11.1 Invoice  
An invoice communicates an amount payable. It does not, by itself, confirm that payment has been received.  
Invoice information:  
* MIEL business name and contact details.  
* Unique invoice number.  
* Customer details.  
* Order reference.  
* Itemised products or services.  
* Quantities.  
* Unit prices.  
* Additional charges.  
* Delivery fee.  
* Discounts.  
* Total payable.  
* Issue date.  
* Payment status.  
## 11.2 Receipt  
A receipt confirms an amount actually received.  
Receipt information:  
* MIEL business name and contact details.  
* Unique receipt number.  
* Customer name.  
* Order reference.  
* Amount received.  
* Payment method.  
* Payment date.  
* Transaction reference where applicable.  
* Outstanding balance, if any.  
* Administrator or system record responsible for issuing it.  
## 11.3 Document Requirements  
* Documents must be downloadable and printable as PDFs.  
* Each document must have a unique number.  
* Documents must be linked to the relevant order.  
* Documents must be retained in order history.  
* Issued documents must not silently change when an order changes.  
* Corrections must preserve the original document and create a corrected version.  
* Receipts must only reflect verified payments.  
Suggested financial_documents fields:  
* id  
* document_number  
* order_id  
* document_type  
* amount  
* payment_status  
* issue_date  
* document_version  
* storage_path  
* issued_by  
* created_at  
## 12. DELIVERY AND COLLECTION  
The website must support:  
* Delivery.  
* Customer collection.  
* Future-date requests.  
* Delivery address collection.  
* Manually entered delivery fees.  
* Dispatch/rider details.  
Delivery fee calculation is manual in the MVP.  
No automatic distance calculation is required.  
MIEL may use independent riders or dispatch companies.  
The MVP does not require a dedicated rider company or rider application.  
Product handling must be considered:  
* Delicate cakes and pastries may require personal delivery or collection.  
* Packaged products may be suitable for dispatch riders.  
* Drinks require appropriate leak-proof packaging and handling.  
The system should allow administrators to record:  
* Delivery method.  
* Rider or dispatch company.  
* Rider contact details where relevant.  
* Dispatch date.  
* Delivery status.  
* Internal delivery notes.  
There is no live GPS tracking requirement.  
## 13. PRODUCT AND AVAILABILITY MANAGEMENT  
Administrators must be able to:  
* Add products.  
* Edit products.  
* Remove or archive products.  
* Upload product images.  
* Update descriptions.  
* Set prices.  
* Assign categories.  
* Update availability.  
* Publish or unpublish products.  
Availability labels must include:  
* Available.  
* Made to Order.  
* Preorder.  
* Limited Availability.  
* Temporarily Unavailable.  
* Sold Out.  
The MVP uses simple product-level availability management.  
It does not require ingredient-level inventory management.  
Stock must not be deducted merely because a customer submits an initial request.  
If numerical stock tracking is implemented, stock should be deducted only when an order is confirmed or approved.  
Administrators must be able to adjust quantities manually.  
## 14. ADMINISTRATIVE DASHBOARD  
The dashboard must provide both co-owners with full administrative access.  
## 14.1 Product Management  
* Add, edit and archive products.  
* Manage product descriptions.  
* Manage prices.  
* Upload and replace images.  
* Manage categories.  
* Update availability.  
* Publish and unpublish products.  
## 14.2 Order Management  
* View all orders.  
* Search and filter orders.  
* View customer information.  
* Review order items.  
* Confirm or decline requests.  
* Update order statuses.  
* Add internal notes.  
* View order history.  
## 14.3 Quotation Management  
* Create quotations.  
* Revise quotations.  
* Record acceptance or rejection.  
* Preserve previous versions.  
## 14.4 Payment Management  
* Record bank transfers.  
* Verify payments.  
* Record payment method.  
* Record partial payments where applicable.  
* View outstanding balances.  
* Manage approved pay-on-delivery orders.  
## 14.5 Financial Documents  
* Generate invoices.  
* Generate receipts.  
* Download and print documents.  
* View previously issued documents.  
* Preserve document versions.  
## 14.6 Delivery Management  
* Enter delivery fees.  
* Record delivery method.  
* Record rider/dispatch information.  
* Update delivery status.  
* Add delivery notes.  
## 14.7 Website Content Management  
Administrators must be able to update selected website content, including:  
* Homepage content.  
* Ingredient Release content.  
* Custom Dessert Experience challenge information.  
* Selected collection information.  
The dashboard should make routine updates possible without requiring code changes.  
## 15. DATA MODEL  
The following entities are proposed for the MVP:  
1. admin_profiles  
2. categories  
3. products  
4. product_images  
5. orders  
6. order_items  
7. quotations  
8. payments  
9. deliveries  
10. order_status_history  
11. admin_audit_logs  
12. site_content  
13. financial_documents  
14. business_settings  
The final database schema will be established during technical implementation.  
Requirements:  
* Use appropriate relationships and foreign keys.  
* Use fixed-precision numeric types for currency.  
* Preserve historical order and pricing information.  
* Use appropriate constraints.  
* Prevent duplicate financial document and order references.  
* Maintain secure access controls.  
* Avoid unnecessary complexity.  
Product price changes must not alter historical order amounts.  
Order items must retain price snapshots from the time the order was submitted or confirmed, as appropriate.  
## 16. SECURITY AND ACCESS CONTROL  
The platform will use Supabase Auth and PostgreSQL Row Level Security.  
Requirements:  
* Separate accounts for both co-owners.  
* Secure authentication.  
* Role-based access control where appropriate.  
* RLS policies for protected database records.  
* Secure storage permissions.  
* Server-side verification of sensitive operations.  
* No service-role key exposed in frontend code.  
* Environment variables used for secrets.  
* HTTPS enabled.  
Administrative operations must not be available to unauthorised users.  
## 17. AUDIT TRAIL  
Important administrative actions must be recorded.  
Examples:  
* Product creation and updates.  
* Price changes.  
* Availability changes.  
* Order status changes.  
* Quotation creation and revisions.  
* Payment verification.  
* Delivery updates.  
* Financial document issuance.  
* Important image changes.  
Audit records should include:  
* Actor.  
* Timestamp.  
* Action.  
* Previous value where applicable.  
* New value where applicable.  
* Reason where relevant.  
Ordinary administrators must not be able to edit or delete audit records through the standard dashboard.  
## 18. IMAGE AND FILE MANAGEMENT  
Product and collection images will be stored using Supabase Storage.  
Supported image formats:  
* JPEG.  
* PNG.  
* WebP.  
Requirements:  
* Validate file type and size.  
* Use appropriate image dimensions.  
* Optimise images for web delivery.  
* Provide suitable image alternatives for different screen sizes where practical.  
* Replace images safely.  
* Avoid deleting assets still needed by historical records.  
## 19. TECHNICAL ARCHITECTURE  
The approved MVP infrastructure is:  

| Component              | Technology                                   |
| ---------------------- | -------------------------------------------- |
| Database               | Supabase PostgreSQL                          |
| Authentication         | Supabase Auth                                |
| File storage           | Supabase Storage                             |
| Hosting and deployment | Vercel                                       |
| Frontend               | To be finalised during implementation        |
| Backend operations     | Secure server-side operations where required |
  
Technical requirements:  
* Supabase is the primary database and authentication provider.  
* Vercel hosts and deploys the website.  
* Sensitive operations must be handled securely.  
* Database access must use appropriate RLS policies.  
* Secrets must not be exposed in client-side code.  
* The frontend must remain maintainable and understandable.  
The MVP should avoid unnecessary infrastructure and overengineering.  
## 20. ERROR HANDLING AND RELIABILITY  
The website must provide clear feedback when:  
* An order request fails.  
* A form contains invalid information.  
* An image fails to load.  
* A payment verification fails.  
* A database operation fails.  
* An administrator cannot complete an action.  
Requirements:  
* Do not silently discard customer submissions.  
* Prevent accidental duplicate submissions where practical.  
* Display clear success and error messages.  
* Preserve entered information where practical after recoverable errors.  
* Provide a useful fallback if animations or optional visual effects fail.  
## 21. BACKUP, RECOVERY AND HANDOVER  
The business must retain control of:  
* Domain.  
* Hosting.  
* Source code.  
* Database.  
* Storage.  
* Payment accounts.  
* Connected services.  
The development handover must include:  
* Project structure.  
* Environment variable documentation.  
* Deployment instructions.  
* Database structure.  
* Authentication and access information.  
* Storage organisation.  
* Backup and restoration instructions.  
Database backups and Storage asset recovery must both be considered.  
Supabase backup, retention and point-in-time recovery capabilities must be checked against the selected plan.  
Original product and brand images should be retained separately.  
## 22. NON-FUNCTIONAL REQUIREMENTS  
## 22.1 Responsiveness  
The website must work on:  
* Desktop.  
* Tablet.  
* Mobile.  
Mobile usability is especially important.  
## 22.2 Performance  
* Optimised images.  
* Efficient loading.  
* Minimal unnecessary scripts.  
* Smooth interactions on capable devices.  
* Static or simplified animation alternatives on slower devices.  
## 22.3 Accessibility  
* Readable text.  
* Adequate colour contrast.  
* Keyboard-accessible navigation.  
* Appropriate labels.  
* Meaningful image descriptions.  
* Reduced-motion support.  
* Functional alternatives to animation-dependent interactions.  
## 22.4 Maintainability  
The codebase must be organised and documented sufficiently for future development.  
The MVP should be straightforward to understand and maintain.  
## 23. OUT OF SCOPE FOR MVP  
The following features are deferred:  
* Live GPS tracking.  
* Dedicated rider application.  
* Automated dispatch integration.  
* WhatsApp automation.  
* Loyalty and referral systems.  
* Subscription services.  
* Advanced analytics.  
* Ingredient-level inventory management.  
* Inventory forecasting.  
* AI product recommendations.  
* Automated challenge games and scoring.  
* Automated participant selection.  
* Multi-branch management.  
* Automatic distance-based delivery fees.  
* Advanced customer accounts and portals.  
* ERP integration.  
These features may be considered in future versions.  
## 24. USER STORIES  
**Customer**  
* As a customer, I want to explore MIEL’s collections so I can discover products and experiences.  
* As a customer, I want to view product prices and availability before requesting an order.  
* As a customer, I want to submit an order request without creating an account.  
* As a customer, I want to request a personalised gift.  
* As a customer, I want to explore the featured ingredient and its special creation.  
* As a customer, I want to participate in dessert challenges.  
* As a customer, I want to receive an order reference after submitting a request.  
* As a customer, I want to understand whether my order is awaiting confirmation, payment or fulfilment.  
**Administrator**  
* As an administrator, I want to manage products and availability.  
* As an administrator, I want to review incoming orders.  
* As an administrator, I want to confirm or decline requests.  
* As an administrator, I want to create and revise quotations.  
* As an administrator, I want to record and verify payments.  
* As an administrator, I want to generate invoices and receipts.  
* As an administrator, I want to manage delivery details.  
* As an administrator, I want to update website content.  
* As an administrator, I want to review the history of important actions.  
## 25. ACCEPTANCE TESTS  
The MVP must pass the following tests before launch.  
**Customer and website**  
**AT-001:** Homepage loads successfully.  
**AT-002:** All four collections are accessible.  
**AT-003:** Product information and availability display correctly.  
**AT-004:** Customers can browse the Everyday Collection.  
**AT-005:** Customers can submit standard order requests.  
**AT-006:** Customers can submit custom gifting requests.  
**AT-007:** Customers can submit Ingredient Release requests where applicable.  
**AT-008:** Customers can submit Custom Dessert Experience entries.  
**AT-009:** Customers receive a unique order reference.  
**AT-010:** The website works on mobile and desktop.  
**Collection interactions**  
**AT-011:** Everyday Collection supports the book-flip menu interaction.  
**AT-012:** Book navigation works through forward and backward controls.  
**AT-013:** Product details and ordering actions remain accessible within or from the book-flip experience.  
**AT-014:** Emotions in a Box uses the silk-page/unwrapping reveal interaction.  
**AT-015:** The Emotions in a Box request form remains accessible without requiring completion of an animation.  
**AT-016:** Ingredient Release uses the pour-scroll interaction.  
**AT-017:** The featured ingredient, story, product and ordering information remain accessible.  
**AT-018:** Custom Dessert Experience uses an interactive reveal for its challenge content.  
**AT-019:** Challenge submissions work independently of the animation.  
**AT-020:** All four interactions retain a consistent MIEL design identity.  
**AT-021:** Reduced-motion settings provide usable alternatives.  
**AT-022:** The website remains functional when animation fails or is disabled.  
**Orders and administration**  
**AT-023:** Both co-owners can log in using separate accounts.  
**AT-024:** Unauthorised users cannot access administrative functions.  
**AT-025:** Administrators can add and edit products.  
**AT-026:** Administrators can update availability.  
**AT-027:** Administrators can review and manage orders.  
**AT-028:** Administrators can update order statuses.  
**AT-029:** Administrators can create and revise quotations.  
**AT-030:** Previous quotation versions remain available.  
**Payments and documents**  
**AT-031:** Administrators can record bank transfers.  
**AT-032:** Payments cannot be marked verified without the required administrative verification.  
**AT-033:** Approved pay-on-delivery orders are supported.  
**AT-034:** The configurable small-payment/large-payment threshold controls the financial document workflow.  
**AT-035:** Small payments generate receipts according to the configured rule.  
**AT-036:** Large payments generate invoices according to the configured rule.  
**AT-037:** Invoices and receipts contain the required information.  
**AT-038:** Financial documents are downloadable and printable.  
**AT-039:** Issued documents are retained in order history.  
**AT-040:** Corrections preserve the original document and create a revised version.  
**Delivery and reliability**  
**AT-041:** Administrators can enter delivery fees manually.  
**AT-042:** Delivery and collection options are supported.  
**AT-043:** Administrators can record dispatch details.  
**AT-044:** Product price changes do not alter historical order amounts.  
**AT-045:** Important administrative actions are recorded in the audit trail.  
**AT-046:** Website forms provide clear validation and error messages.  
**AT-047:** The website remains usable when optional animations are disabled.  
## 26. OPEN BUSINESS DECISIONS  
The following decisions must be finalised by the owners before or during implementation:  
1. The actual monetary threshold separating small payments from large payments.  
2. Final product prices.  
3. Delivery fees and delivery zones.  
4. Final product descriptions and photography.  
5. Contact details and official business information.  
6. Final payment gateway selection, if online payment is included at launch.  
7. Product preparation and storage policies.  
8. Final collection content and package options.  
9. Final order confirmation and cancellation policies.  
No business price, threshold, fee or policy should be invented by the development process.  
## 27. RELEASE REQUIREMENTS — DEFINITION OF DONE  
The MVP is ready for launch when:  
* All required pages are functional.  
* All four collections are represented.  
* Each collection has its approved signature interaction.  
* Customers can browse and submit requests.  
* Both co-owners can access the administrative dashboard.  
* Product and availability management work.  
* Order review and status management work.  
* Quotations can be created and revised.  
* Payment records can be maintained.  
* Invoices and receipts can be generated and retained.  
* Delivery and collection information can be managed.  
* Security policies are implemented.  
* Mobile responsiveness is verified.  
* Animation fallbacks are functional.  
* Backups and handover documentation are prepared.  
* The website has been tested before public launch.  
## 28. FINAL PRODUCT DIRECTION  
MIEL should feel like a premium culinary world rather than a conventional online bakery.  
Its digital experience should combine editorial refinement, emotional storytelling and practical commerce.  
The four collections should each have their own distinctive interaction:  
* **Everyday Collection:** Book Flip.  
* **Emotions in a Box:** Silk Page / Unwrapping Reveal.  
* **Ingredient Release:** Pour Scroll.  
* **Custom Dessert Experience:** Interactive Reveal.  
These interactions must not compromise the website’s primary purpose: helping customers discover MIEL’s products and experiences and submit requests easily.  
The MVP should be visually distinctive but technically manageable, secure, responsive and ready to grow with the business.  
**MIEL — The Art of Thoughtful Indulgence.**  
