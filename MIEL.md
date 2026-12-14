## MIEL  
## COMPLETE TECHNICAL ARCHITECTURE  
**Version:** 1.0 **Product:** MIEL E-commerce and Culinary Experience Platform **Architecture Status:** Proposed architecture based on approved MVP requirements  
   
⸻  
   
## 1. SYSTEM OVERVIEW  
## 1.1 Product Description  
MIEL is a contemporary culinary and indulgence brand offering everyday food products, personalised gifting, ingredient-led releases and interactive custom dessert experiences.  
The MIEL digital platform will serve as the primary customer-facing storefront and internal business management system.  
It will enable customers to:  
* Discover and browse products.  
* Submit product order requests.  
* Request personalised food gifts.  
* Explore featured ingredient releases.  
* Participate in custom dessert challenges.  
* Track orders using an order reference and phone number.  
It will enable MIEL administrators to:  
* Manage products and collections.  
* Receive and process orders.  
* Review custom requests.  
* Prepare quotations.  
* Record and verify payments.  
* Generate invoices and receipts.  
* Manage delivery information.  
* Update website content.  
* Monitor business operations.  
The platform will initially operate through a web application. A dedicated mobile application, rider application and automated dispatch infrastructure are outside the MVP scope.  
## 1.2 Architectural Objectives  
The architecture must:  
1. Support all four MIEL experiences.  
2. Provide a responsive customer storefront.  
3. Provide a secure administrative dashboard.  
4. Support manual order confirmation and quotation workflows.  
5. Maintain reliable financial and order records.  
6. Support future product and business expansion.  
7. Deliver rich visual experiences without compromising performance.  
8. Keep the system maintainable by a small development team.  
9. Separate presentation, business logic and data management.  
10. Avoid unnecessary infrastructure and operational complexity.  
   
⸻  
   
## 2. TECHNOLOGY STACK  
The following stack has been selected for the MVP.  

| Layer | Technology | Responsibility |
| ------------------ | ----------------------------- | -------------------------------------------- |
| Frontend framework | Next.js | Application structure and rendering |
| Language | TypeScript | Application logic and type safety |
| Styling | Tailwind CSS | Responsive interface styling |
| UI animation | Motion | Interface transitions and micro-interactions |
| Advanced animation | GSAP + ScrollTrigger | Scroll-based storytelling |
| Database | Supabase PostgreSQL | Persistent application data |
| Authentication | Supabase Auth | Administrator authentication |
| File storage | Supabase Storage | Product images and media |
| Backend | Next.js server-side functions | Business logic and secure operations |
| Hosting | Vercel | Application deployment |
| Version control | GitHub | Source code and change management |
  
**2.1 Technology Responsibilities**  
**Next.js**  
Handles:  
* Public website pages.  
* Administrative pages.  
* Routing.  
* Server-side rendering.  
* Server-side business operations.  
* API endpoints where required.  
**TypeScript**  
Provides:  
* Defined data structures.  
* Type checking.  
* More predictable application behaviour.  
* Better maintainability.  
**Tailwind CSS**  
Handles:  
* Layout.  
* Responsive styling.  
* Typography.  
* Colours.  
* Spacing.  
* Component presentation.  
**Motion**  
Handles:  
* Navigation transitions.  
* Button interactions.  
* Modal animations.  
* Dropdowns.  
* Small content reveals.  
**GSAP and ScrollTrigger**  
Handle:  
* Book Flip.  
* Silk Page.  
* Pour Scroll.  
* Interactive Reveal.  
* More complex scroll-based storytelling.  
The two animation systems must not control the same animated element.  
**Supabase**  
Provides:  
* PostgreSQL database.  
* Administrator authentication.  
* Media storage.  
* Row Level Security.  
**Vercel**  
Hosts and deploys the Next.js application.  
**GitHub**  
Maintains:  
* Source code.  
* Version history.  
* Development branches.  
* Deployment integration.  
   
⸻  
   
## 3. HIGH-LEVEL SYSTEM ARCHITECTURE  
The platform is organised into five primary layers.  
## Layer 1: Presentation Layer  
This is everything users see and interact with.  
It contains:  
**Customer storefront**  
* Home.  
* Shop.  
* Emotions in a Box.  
* Ingredient Release.  
* Custom Dessert Experience.  
* About and Contact.  
* Order tracking.  
**Administrative interface**  
* Admin login.  
* Dashboard.  
* Product management.  
* Order management.  
* Quotations.  
* Payments.  
* Financial documents.  
* Delivery management.  
* Website content.  
* Settings.  
## Layer 2: Application Layer  
This connects the interface to the system’s operations.  
Responsibilities:  
* Form submission.  
* Input validation.  
* Data retrieval.  
* Order creation.  
* Customer information handling.  
* Status updates.  
* Administrative actions.  
* Content management.  
## Layer 3: Business Logic Layer  
This contains the rules governing MIEL’s operations.  
Examples:  
* Generate unique order references.  
* Calculate order totals.  
* Apply delivery charges.  
* Manage quotation acceptance.  
* Verify payment records.  
* Generate financial documents.  
* Enforce permitted order-status transitions.  
* Check administrator permissions.  
Sensitive business operations must run on the server.  
## Layer 4: Data Layer  
Supabase PostgreSQL stores:  
* Customers.  
* Products.  
* Orders.  
* Order items.  
* Quotations.  
* Payments.  
* Deliveries.  
* Financial documents.  
* Administrative records.  
* Website content.  
Supabase Storage holds uploaded images and other media.  
## Layer 5: Infrastructure Layer  
This includes:  
* Vercel hosting.  
* Supabase infrastructure.  
* GitHub repository.  
* Environment configuration.  
* Deployment and monitoring.  
   
⸻  
   
## 4. APPLICATION ARCHITECTURE  
## 4.1 Application Structure  
MIEL will operate as one Next.js application with two primary environments within the same application:  
1. Public storefront.  
2. Protected administrative dashboard.  
The storefront does not require customer accounts for the MVP.  
The administrative dashboard requires authenticated access.  
## 4.2 Frontend Architecture  
The frontend will use Next.js App Router.  
Server Components will be the default.  
Client Components will be used where browser interaction is necessary, including:  
* Interactive forms.  
* Animations.  
* Menus.  
* Modals.  
* Interactive collection experiences.  
The frontend will be organised into reusable components.  
**Shared components**  
* Header.  
* Navigation.  
* Footer.  
* Buttons.  
* Form fields.  
* Product cards.  
* Product galleries.  
* Modals.  
* Loading indicators.  
* Notifications.  
* Order status indicators.  
**Collection components**  
* BookFlip.  
* SilkPage.  
* PourScroll.  
* InteractiveReveal.  
Each collection experience will have its own visual implementation while sharing the overall MIEL design system.  
## 4.3 Backend Architecture  
Next.js server-side functions will handle secure operations.  
These include:  
* Creating orders.  
* Validating order requests.  
* Generating order references.  
* Creating quotations.  
* Accepting quotations.  
* Recording payments.  
* Generating invoices and receipts.  
* Updating order statuses.  
* Managing administrator actions.  
The browser must not be trusted to perform sensitive calculations or authorise administrative actions.  
   
⸻  
   
## 5. FOUR COLLECTION EXPERIENCE ARCHITECTURE  
Each MIEL experience has a dedicated customer-facing module.  
## 5.1 Everyday Collection  
Purpose: Display MIEL’s regular products.  
Initial products include:  
* Peanuts.  
* Chin-chin.  
* Zobo.  
* Tigernut milk.  
Functions:  
* Product browsing.  
* Product details.  
* Images.  
* Pricing.  
* Availability.  
* Quantity selection.  
* Order request submission.  
Signature interaction: Book Flip.  
The Book Flip presents the collection as a digital culinary journal or cookbook.  
The animation must not interfere with product browsing or ordering.  
## 5.2 Emotions in a Box  
Purpose: Allow customers to request personalised food gifts.  
Functions:  
* Explore gifting occasions and emotions.  
* Select available gifting options.  
* Submit recipient information.  
* Select preferred delivery date.  
* Add personal messages.  
* Submit custom requirements.  
* Receive a manually reviewed quotation.  
Signature interaction: Silk Page.  
The Silk Page provides an unwrapping-inspired visual experience.  
The physical gift may include:  
* Food selections.  
* Drinks where applicable.  
* Floral box-lid design.  
* Detachable plush teddy-bear charm.  
* Handwritten note.  
The platform collects the request. MIEL reviews and confirms the final arrangement and price manually.  
## 5.3 Ingredient Release  
Purpose: Introduce customers to selected ingredients through special culinary creations.  
Functions:  
* Display the featured ingredient.  
* Tell its story.  
* Present the special product.  
* Display pricing and availability.  
* Accept order or preorder requests.  
Signature interaction: Pour Scroll.  
Only one active featured release is required for the MVP.  
## 5.4 Custom Dessert Experience  
Purpose: Allow selected customers to participate in custom dessert experiences through periodic challenges.  
Functions:  
* Display the current challenge.  
* Explain participation requirements.  
* Accept submissions.  
* Display relevant challenge information.  
* Allow MIEL to review entries manually.  
* Record selected participants.  
Signature interaction: Interactive Reveal.  
The selected participant can customise a dessert using approved and tested options at a discounted price.  
Automated game mechanics, scoring and participant selection are not required for the MVP.  
   
⸻  
   
## 6. ORDER MANAGEMENT ARCHITECTURE  
## 6.1 Order Submission  
Customers can submit orders without creating accounts.  
The process:  
1. Customer browses products.  
2. Customer selects products and quantities.  
3. Customer enters contact and delivery information.  
4. Customer submits the request.  
5. Server validates the information.  
6. Server creates the order record.  
7. Server generates a unique order reference.  
8. Customer receives an acknowledgement.  
Submitting an order request does not mean the order has been accepted.  
## 6.2 Order Review  
MIEL administrators review each request.  
They check:  
* Product availability.  
* Production capacity.  
* Requested date.  
* Delivery arrangements.  
* Special instructions.  
* Pricing requirements.  
The administrator can confirm, decline or request further information.  
## 6.3 Quotation Process  
Where applicable:  
1. MIEL prepares a quotation.  
2. Product prices are recorded.  
3. Additional charges are included.  
4. Delivery charges are calculated or entered manually.  
5. Customer receives the final quotation.  
6. Customer accepts or declines.  
The quotation must retain its original values even if product prices change later.  
## 6.4 Order Statuses  
The application will support:  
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
Status changes must be recorded in order-status history.  
Only permitted transitions should be allowed.  
## 6.5 Order Tracking  
Customers will track orders using:  
* Unique order reference.  
* Phone number associated with the order.  
The tracking endpoint must validate both values.  
It must also use rate limiting and avoid exposing unnecessary customer information.  
Customer accounts are not required for this feature.  
   
⸻  
   
## 7. PAYMENT AND FINANCIAL DOCUMENT ARCHITECTURE  
## 7.1 Payment Methods  
The MVP supports:  
* Bank transfer.  
* Online payment, subject to payment gateway integration.  
* Pay-on-delivery, where approved by MIEL.  
Bank transfers are manually verified.  
Online payments must be verified server-side through the payment provider.  
The application must never assume that a payment succeeded simply because the customer reached a success page.  
## 7.2 Payment Records  
Payment records must contain:  
* Order reference.  
* Amount.  
* Payment method.  
* Payment date.  
* Transaction reference where applicable.  
* Verification status.  
* Administrator or system responsible for verification.  
## 7.3 Invoices and Receipts  
The platform must support two financial document types.  
**Invoices**  
* Used for larger payments according to a configurable threshold.  
* Request payment.  
* Show the amount payable.  
* Include itemised order information.  
**Receipts**  
* Used for smaller payments.  
* Confirm actual verified payment.  
* Show the amount received.  
* Include payment method and transaction reference where applicable.  
The threshold will be configurable by an authorised administrator. The actual amount has not yet been determined.  
Financial documents must:  
* Have unique document numbers.  
* Be associated with orders.  
* Support PDF download and printing.  
* Retain historical records.  
* Preserve original documents when corrections are made.  
A receipt must not be generated as proof of payment before the payment has been verified.  
   
⸻  
   
## 8. DELIVERY ARCHITECTURE  
MIEL will initially work with independent riders and dispatch companies.  
The application will support:  
* Delivery address collection.  
* Delivery fee entry.  
* Rider or dispatch company details.  
* Dispatch assignment records.  
* Delivery status.  
* Internal delivery notes.  
* Delivery completion records.  
Delivery fees will be entered manually.  
The MVP will not include:  
* GPS tracking.  
* Rider mobile applications.  
* Automatic distance calculation.  
* Dispatch-company API integration.  
* Automated rider assignment.  
   
⸻  
   
## 9. DATABASE AND STORAGE ARCHITECTURE  
Supabase PostgreSQL is the primary relational database.  
The database will be organised around the following entities:  
**Administration**  
* admin_profiles  
* admin_audit_logs  
**Products and content**  
* categories  
* products  
* product_images  
* site_content  
* business_settings  
**Customers and orders**  
* customers  
* orders  
* order_items  
* order_status_history  
**Special experiences**  
* gifting_requests  
* ingredient_releases  
* challenge_entries  
**Financial management**  
* quotations  
* payments  
* financial_documents  
**Delivery**  
* deliveries  
The database must preserve historical order prices, quotations, payment records and financial documents.  
Product prices changing later must not silently modify existing orders.  
Supabase Storage will contain:  
* Product photographs.  
* Collection images.  
* Website media.  
* Relevant administrative uploads.  
Private files must use appropriate access controls.  
The complete field definitions, relationships, constraints and policies belong in the separate Database Architecture document.  
   
⸻  
   
## 10. AUTHENTICATION AND AUTHORISATION  
## 10.1 Customer Access  
Customers do not need accounts to:  
* Browse products.  
* Submit order requests.  
* Request gifts.  
* Participate in challenges.  
* Track orders.  
## 10.2 Administrator Access  
The two co-founders will have separate administrator accounts.  
Initially, both will have equal administrative permissions.  
There will be no public administrator registration.  
Administrator access will be protected using Supabase Auth.  
## 10.3 Security Rules  
* All exposed database tables must have appropriate Row Level Security policies.  
* Administrative permissions must be validated server-side.  
* Do not trust user-editable metadata for administrator authorisation.  
* Never expose the Supabase service-role key in frontend code.  
* Validate all incoming data.  
* Restrict sensitive operations to authorised administrators.  
* Maintain an administrative audit trail.  
* Protect customer tracking endpoints against abuse.  
* Keep private credentials in secure environment variables.  
   
⸻  
   
## 11. ANIMATION AND INTERACTION ARCHITECTURE  
MIEL’s visual identity is expressed through four collection-specific interactions.  

| Experience         | Animation          | Technology |
| ------------------ | ------------------ | ---------- |
| Everyday           | Book Flip          | GSAP       |
| Emotions in a Box  | Silk Page          | GSAP       |
| Ingredient Release | Pour Scroll        | GSAP       |
| Custom Dessert     | Interactive Reveal | GSAP       |
  
Motion will handle smaller interface interactions.  
GSAP will handle more complex visual storytelling.  
Implementation requirements:  
1. Animation components must be isolated.  
2. Animation code must not contain order or payment logic.  
3. Complex animations should load only when needed.  
4. Animation instances must be cleaned up correctly.  
5. Reduced-motion preferences must be respected.  
6. Animations must not block essential functionality.  
7. Mobile performance must be considered.  
8. Simpler alternatives must be available for slower devices.  
The target is approximately 60 FPS on capable devices.  
   
⸻  
   
## 12. WEBSITE AND ADMINISTRATIVE ROUTING  
## 12.1 Public Routes  
* /  
* /shop  
* /emotions-in-a-box  
* /ingredient-release  
* /custom-dessert  
* /about  
* /contact  
* /track-order  
## 12.2 Administrative Routes  
* /admin/login  
* /admin/dashboard  
* /admin/products  
* /admin/orders  
* /admin/quotations  
* /admin/payments  
* /admin/documents  
* /admin/deliveries  
* /admin/content  
* /admin/settings  
Administrative routes must require authentication and authorisation.  
   
⸻  
   
## 13. PROJECT FILE STRUCTURE  
The proposed project structure:  
```
miel/
│
├── app/
│   ├── (storefront)/
│   │   ├── page.tsx
│   │   ├── shop/
│   │   ├── emotions-in-a-box/
│   │   ├── ingredient-release/
│   │   ├── custom-dessert/
│   │   ├── about/
│   │   ├── contact/
│   │   └── track-order/
│   │
│   ├── admin/
│   │   ├── login/
│   │   ├── dashboard/
│   │   ├── products/
│   │   ├── orders/
│   │   ├── quotations/
│   │   ├── payments/
│   │   ├── documents/
│   │   ├── deliveries/
│   │   ├── content/
│   │   └── settings/
│   │
│   └── api/
│
├── components/
│   ├── ui/
│   ├── layout/
│   ├── products/
│   ├── forms/
│   ├── admin/
│   └── animations/
│       ├── BookFlip/
│       ├── SilkPage/
│       ├── PourScroll/
│       └── InteractiveReveal/
│
├── lib/
│   ├── supabase/
│   ├── validations/
│   ├── calculations/
│   ├── permissions/
│   ├── orders/
│   ├── payments/
│   └── utilities/
│
├── types/
│
├── public/
│   ├── images/
│   ├── fonts/
│   └── assets/
│
├── tests/
│
├── .env.example
├── package.json
└── README.md

```
The exact implementation may introduce additional files as the application develops.  
   
⸻  
   
## 14. THIRD-PARTY INTEGRATIONS  
The architecture allows for external services where necessary.  
**Payment gateway**  
Required for online payment processing.  
The specific provider has not yet been selected.  
**Email or notification service**  
May be used for order acknowledgements, quotations and status notifications.  
The initial notification implementation can be kept simple.  
**Delivery providers**  
Independent dispatch companies will be used.  
No automated dispatch integration is required for the MVP.  
External integrations must be introduced through secure server-side operations.  
   
⸻  
   
## 15. DEPLOYMENT ARCHITECTURE  
## 15.1 Development  
Local development will use:  
* Next.js development environment.  
* TypeScript.  
* Git.  
* Supabase project credentials.  
## 15.2 Version Control  
GitHub will hold the application source code.  
Changes should be committed in manageable units.  
The main branch should contain stable code.  
## 15.3 Hosting  
Vercel will host the Next.js application.  
Supabase will provide database, authentication and storage services.  
## 15.4 Environment Variables  
Sensitive credentials must be stored in environment configuration.  
An .env.example file will document the required variable names without exposing actual credentials.  
Production secrets must not be committed to GitHub.  
   
⸻  
   
## 16. PERFORMANCE, ACCESSIBILITY AND RELIABILITY  
The application must:  
* Be responsive across mobile, tablet and desktop.  
* Optimise product images.  
* Lazy-load heavy media and complex animation components.  
* Avoid unnecessary client-side rendering.  
* Provide clear loading and error states.  
* Use accessible form labels.  
* Support keyboard navigation.  
* Maintain sufficient colour contrast.  
* Respect reduced-motion settings.  
* Preserve essential functionality when animations are unavailable.  
Order submission and payment recording must be reliable.  
Critical business operations should provide clear success and failure responses.  
   
⸻  
   
## 17. BACKUP, AUDIT AND DATA MANAGEMENT  
The platform must maintain reliable business records.  
Important records include:  
* Orders.  
* Order items.  
* Quotations.  
* Payments.  
* Invoices.  
* Receipts.  
* Delivery records.  
* Administrative changes.  
Administrative actions affecting important business records should be logged.  
Database backup and recovery arrangements must be configured before production launch.  
Historical financial records must not be silently overwritten.  
   
⸻  
   
## 18. OUT-OF-SCOPE FEATURES  
The following are excluded from the initial MVP:  
* Dedicated Android or iOS applications.  
* Customer account dashboards.  
* Rider applications.  
* Live GPS tracking.  
* Automated dispatch assignment.  
* Automatic delivery-distance calculations.  
* Loyalty programmes.  
* Referral programmes.  
* Subscriptions.  
* Automated challenge scoring.  
* AI food recommendations.  
* Advanced inventory management.  
* Ingredient-level stock forecasting.  
* Multi-branch management.  
* Advanced ERP functionality.  
These may be considered in later development phases.  
   
⸻  
   
## 19. IMPLEMENTATION SEQUENCE  
Development should follow a dependency-aware sequence.  
## Phase 1: Project Foundation  
* Create Next.js project.  
* Configure TypeScript.  
* Configure Tailwind CSS.  
* Connect GitHub.  
* Configure Vercel.  
* Establish the project structure.  
* Configure environment variables.  
## Phase 2: Supabase Foundation  
* Create Supabase project.  
* Configure PostgreSQL.  
* Create database entities.  
* Configure relationships and constraints.  
* Configure authentication.  
* Implement Row Level Security.  
* Configure storage buckets.  
* Test permissions.  
## Phase 3: Core Application  
* Build shared layout.  
* Build navigation.  
* Build storefront pages.  
* Build product components.  
* Implement product data retrieval.  
* Build forms and validation.  
## Phase 4: Order Management  
* Implement order submission.  
* Generate unique order references.  
* Implement order review.  
* Implement order status management.  
* Implement customer order tracking.  
## Phase 5: Special Experiences  
* Implement gifting requests.  
* Implement ingredient releases.  
* Implement challenge submissions.  
* Implement collection-specific interactions.  
## Phase 6: Administration  
* Implement administrator authentication.  
* Build dashboard.  
* Build product management.  
* Build order management.  
* Build quotation management.  
* Build payment records.  
* Build delivery management.  
* Build content management.  
## Phase 7: Financial Management  
* Implement invoices.  
* Implement receipts.  
* Implement configurable document threshold.  
* Implement PDF generation.  
* Test historical document preservation.  
## Phase 8: Integrations and Quality Assurance  
* Integrate online payment provider.  
* Test server-side payment verification.  
* Test all customer workflows.  
* Test administrative permissions.  
* Test mobile responsiveness.  
* Test accessibility.  
* Test performance.  
* Test failure scenarios.  
## Phase 9: Production Launch  
* Configure production environment.  
* Verify database security.  
* Verify backups.  
* Deploy to Vercel.  
* Configure domain.  
* Perform final production testing.  
   
⸻  
   
## 20. ARCHITECTURAL DECISIONS AND PENDING ITEMS  
## Approved decisions  
* Next.js App Router.  
* TypeScript.  
* Tailwind CSS.  
* Motion.  
* GSAP and ScrollTrigger.  
* Supabase.  
* Vercel.  
* GitHub.  
* Guest customer ordering.  
* Order tracking through order reference and phone number.  
* Separate administrator accounts for both co-founders.  
* Equal initial administrator permissions.  
* Manual order confirmation.  
* Manual bank-transfer verification.  
* Manual delivery-fee entry.  
* Four collection-specific visual experiences.  
* Invoice and receipt functionality.  
## Decisions still pending  
1. Online payment provider.  
2. Exact invoice-versus-receipt threshold.  
3. Notification provider and delivery method.  
4. Final domain and production configuration.  
5. Final database schema and security policy approval.  
6. Final financial-document numbering format.  
7. Backup retention and recovery configuration.  
These must be resolved before the relevant production features are launched.  
   
⸻  
   
## 21. FINAL ARCHITECTURAL PRINCIPLE  
MIEL should be built as a modular, maintainable web application.  
The storefront, collection experiences, order management, financial operations and administration must work together without becoming tightly coupled.  
The visual experience should express MIEL’s identity, but the underlying system must prioritise reliability, security, clear business processes and maintainability.  
The MVP should solve the actual operational needs of MIEL today while leaving room for the brand to grow into a larger culinary and lifestyle business.  
