## MIEL  
## DATABASE ARCHITECTURE  
**Project:** MIEL — The Art of Thoughtful Indulgence **Version:** 1.0 **Stage:** Technical Architecture **Database:** Supabase PostgreSQL **Application:** Next.js App Router + TypeScript **Storage:** Supabase Storage  
   
⸻  
   
## 1. ARCHITECTURE OBJECTIVE  
The database must support MIEL’s four customer experiences, product management, order processing, quotations, payments, invoices, receipts, delivery coordination and administrative operations.  
It must be:  
* Secure and access-controlled.  
* Maintainable by two co-owners.  
* Scalable without unnecessary complexity.  
* Structured to preserve historical transaction records.  
* Flexible enough to accommodate new products and experiences.  
* Compatible with the approved MVP requirements.  
The database should store business information and operational records. Visual animations and frontend interactions should remain separate from the database.  
## 2. DATABASE STRUCTURE OVERVIEW  
The database is organised into seven functional groups:  
1. Administration and Access Control  
2. Product and Catalogue Management  
3. Customer and Order Management  
4. Experience-Specific Requests  
5. Quotations and Financial Records  
6. Delivery and Fulfilment  
7. Website Content and Business Settings  
   
⸻  
   
## 3. TABLE DEFINITIONS  
## A. ADMINISTRATION AND ACCESS CONTROL  
**TABLE: admin_profiles**  
Stores the profiles of authorised MIEL administrators.  

| Field      | Data Type   | Description                                |
| ---------- | ----------- | ------------------------------------------ |
| id         | UUID        | Primary key; references Supabase Auth user |
| full_name  | TEXT        | Administrator’s name                       |
| email      | TEXT        | Administrator’s email                      |
| role       | TEXT        | Owner or administrator                     |
| is_active  | BOOLEAN     | Whether access is active                   |
| created_at | TIMESTAMPTZ | Date created                               |
| updated_at | TIMESTAMPTZ | Last update                                |
  
**Rules:**  
* Only authorised administrators can access the dashboard.  
* Public registration must be disabled.  
* Both co-owners initially receive equivalent administrative permissions.  
* Access must be verified using trusted server-side records.  
* User-editable profile metadata must never determine administrative permissions.  
**TABLE: admin_audit_logs**  
Records important administrative actions.  

| Field         | Data Type   | Description                    |
| ------------- | ----------- | ------------------------------ |
| id            | UUID        | Primary key                    |
| admin_id      | UUID        | Administrator responsible      |
| action        | TEXT        | Action performed               |
| entity_type   | TEXT        | Record category                |
| entity_id     | UUID        | Affected record                |
| previous_data | JSONB       | Previous values where relevant |
| new_data      | JSONB       | Updated values where relevant  |
| created_at    | TIMESTAMPTZ | Action timestamp               |
  
Examples:  
* Product price changed.  
* Order confirmed.  
* Payment verified.  
* Quotation updated.  
* Financial document issued.  
* Product marked unavailable.  
Sensitive information should not be unnecessarily copied into audit logs.  
   
⸻  
   
## B. PRODUCT AND CATALOGUE MANAGEMENT  
**TABLE: categories**  
Stores product categories.  

| Field         | Data Type   | Description           |
| ------------- | ----------- | --------------------- |
| id            | UUID        | Primary key           |
| name          | TEXT        | Category name         |
| slug          | TEXT        | Unique URL identifier |
| description   | TEXT        | Category description  |
| image_url     | TEXT        | Category image        |
| is_active     | BOOLEAN     | Visibility status     |
| display_order | INTEGER     | Display position      |
| created_at    | TIMESTAMPTZ | Date created          |
| updated_at    | TIMESTAMPTZ | Last update           |
  
Examples:  
* Snacks  
* Drinks  
* Desserts  
* Pastries  
* Gift Boxes  
Categories are editable by administrators.  
**TABLE: products**  
Stores all products available through MIEL.  

| Field               | Data Type     | Description                        |
| ------------------- | ------------- | ---------------------------------- |
| id                  | UUID          | Primary key                        |
| category_id         | UUID          | References categories              |
| name                | TEXT          | Product name                       |
| slug                | TEXT          | Unique URL identifier              |
| description         | TEXT          | Product description                |
| ingredients         | TEXT          | Ingredient information             |
| price               | NUMERIC(12,2) | Current selling price              |
| currency            | TEXT          | Default NGN                        |
| availability_status | TEXT          | Product availability               |
| stock_quantity      | INTEGER       | Optional product quantity          |
| track_stock         | BOOLEAN       | Whether numerical stock is tracked |
| is_featured         | BOOLEAN       | Featured product indicator         |
| is_published        | BOOLEAN       | Whether customers can see it       |
| created_at          | TIMESTAMPTZ   | Date created                       |
| updated_at          | TIMESTAMPTZ   | Last update                        |
  
Availability values:  
* AVAILABLE  
* MADE_TO_ORDER  
* PREORDER  
* LIMITED_AVAILABILITY  
* TEMPORARILY_UNAVAILABLE  
* SOLD_OUT  
**Important rules:**  
* Products should not be deleted if they are referenced by historical orders.  
* Administrators should archive or unpublish products instead.  
* Stock should not automatically decrease when a customer submits an order request.  
* Where numerical stock is enabled, adjustments should happen at the appropriate confirmed-order stage.  
* Prices must be captured separately in order records so historical orders remain accurate when product prices change.  
**TABLE: product_images**  
Allows multiple images per product.  

| Field         | Data Type   | Description               |
| ------------- | ----------- | ------------------------- |
| id            | UUID        | Primary key               |
| product_id    | UUID        | References products       |
| image_url     | TEXT        | Image storage path or URL |
| alt_text      | TEXT        | Image description         |
| display_order | INTEGER     | Image position            |
| is_primary    | BOOLEAN     | Main product image        |
| created_at    | TIMESTAMPTZ | Date uploaded             |
  
Images should be stored in Supabase Storage rather than directly inside PostgreSQL.  
   
⸻  
   
## C. CUSTOMER AND ORDER MANAGEMENT  
**TABLE: customers**  
Stores customer information.  

| Field      | Data Type   | Description     |
| ---------- | ----------- | --------------- |
| id         | UUID        | Primary key     |
| full_name  | TEXT        | Customer’s name |
| email      | TEXT        | Email address   |
| phone      | TEXT        | Phone number    |
| created_at | TIMESTAMPTZ | Date created    |
| updated_at | TIMESTAMPTZ | Last update     |
  
Customer accounts are not required for the MVP.  
Customer records can be created or matched when an order request is submitted.  
A customer may have multiple orders.  
**TABLE: orders**  
The central table for all customer order requests.  

| Field            | Data Type     | Description                      |
| ---------------- | ------------- | -------------------------------- |
| id               | UUID          | Primary key                      |
| order_reference  | TEXT          | Unique customer-facing reference |
| customer_id      | UUID          | References customers             |
| experience_type  | TEXT          | Type of MIEL experience          |
| order_status     | TEXT          | Current order status             |
| requested_date   | DATE          | Customer’s preferred date        |
| fulfilment_type  | TEXT          | Delivery or collection           |
| delivery_address | TEXT          | Delivery address                 |
| customer_note    | TEXT          | General customer instructions    |
| subtotal         | NUMERIC(12,2) | Product subtotal                 |
| delivery_fee     | NUMERIC(12,2) | Confirmed delivery fee           |
| discount_amount  | NUMERIC(12,2) | Approved discount                |
| total_amount     | NUMERIC(12,2) | Final confirmed amount           |
| created_at       | TIMESTAMPTZ   | Request date                     |
| updated_at       | TIMESTAMPTZ   | Last update                      |
  
Experience types:  
* EVERYDAY_COLLECTION  
* EMOTIONS_IN_A_BOX  
* INGREDIENT_RELEASE  
* CUSTOM_DESSERT  
Order statuses:  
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
**Rules:**  
* Every order receives a unique reference generated securely.  
* A customer can submit more than one order.  
* An order can contain multiple order items.  
* A submitted request is not automatically an accepted order.  
* The final amount is established after MIEL reviews availability, delivery and other applicable charges.  
* Customer-facing status information must not expose internal administrative notes.  
**TABLE: order_items**  
Stores the products included in an order.  

| Field | Data Type | Description |
| -------------------- | ------------- | ---------------------------------------------- |
| id | UUID | Primary key |
| order_id | UUID | References orders |
| product_id | UUID | References products; nullable for custom items |
| product_name | TEXT | Product name snapshot |
| quantity | INTEGER | Quantity requested |
| unit_price | NUMERIC(12,2) | Price at order confirmation |
| line_total | NUMERIC(12,2) | Total for this item |
| special_instructions | TEXT | Item-specific instructions |
| created_at | TIMESTAMPTZ | Date created |
  
**Important:** Product names and prices must be preserved as snapshots. Changing a product’s current price must not alter an existing order.  
   
⸻  
   
## 4. EXPERIENCE-SPECIFIC TABLES  
MIEL has four different experiences. They share the main order system, but certain experiences require additional information.  
## TABLE: gifting_requests  
Supports Emotions in a Box.  

| Field                | Data Type   | Description                  |
| -------------------- | ----------- | ---------------------------- |
| id                   | UUID        | Primary key                  |
| order_id             | UUID        | References orders            |
| emotion_or_occasion  | TEXT        | Selected emotion or occasion |
| recipient_name       | TEXT        | Recipient’s name             |
| recipient_phone      | TEXT        | Recipient’s phone            |
| personalised_message | TEXT        | Message for the recipient    |
| preferred_theme      | TEXT        | Optional design preference   |
| special_instructions | TEXT        | Additional requests          |
| created_at           | TIMESTAMPTZ | Date created                 |
  
This allows MIEL to review the emotional purpose and personalisation requirements before preparing a quotation.  
## TABLE: ingredient_releases  
Stores featured ingredient campaigns.  

| Field           | Data Type   | Description                     |
| --------------- | ----------- | ------------------------------- |
| id              | UUID        | Primary key                     |
| ingredient_name | TEXT        | Featured ingredient             |
| title           | TEXT        | Release title                   |
| story           | TEXT        | Ingredient background and story |
| product_id      | UUID        | Associated product              |
| hero_image_url  | TEXT        | Main campaign image             |
| start_date      | DATE        | Release start                   |
| end_date        | DATE        | Release end                     |
| release_status  | TEXT        | Draft, active, ended            |
| created_at      | TIMESTAMPTZ | Date created                    |
| updated_at      | TIMESTAMPTZ | Last update                     |
  
Only one active featured release is required for the initial MVP.  
## TABLE: challenge_entries  
Supports the Custom Dessert Experience.  

| Field | Data Type | Description |
| ------------------- | ----------- | ------------------------------------------------------- |
| id | UUID | Primary key |
| customer_id | UUID | References customers |
| challenge_title | TEXT | Challenge entered |
| submission_text | TEXT | Customer’s response |
| submission_data | JSONB | Optional structured customisation or submission details |
| selection_status | TEXT | Pending, selected, not selected |
| administrator_notes | TEXT | Private review notes |
| created_at | TIMESTAMPTZ | Submission date |
| updated_at | TIMESTAMPTZ | Last update |
  
The challenge itself can be managed through the website content system or a separate challenge table if recurring challenges require more detailed administration.  
Selected participants may subsequently have an associated order.  
Selection remains manual in the MVP.  
   
⸻  
   
## 5. QUOTATIONS AND FINANCIAL RECORDS  
## TABLE: quotations  
Stores quotations sent to customers.  

| Field            | Data Type     | Description                              |
| ---------------- | ------------- | ---------------------------------------- |
| id               | UUID          | Primary key                              |
| order_id         | UUID          | References orders                        |
| quotation_number | TEXT          | Unique quotation number                  |
| version          | INTEGER       | Quotation version                        |
| subtotal         | NUMERIC(12,2) | Product subtotal                         |
| delivery_fee     | NUMERIC(12,2) | Delivery charge                          |
| discount_amount  | NUMERIC(12,2) | Approved discount                        |
| total_amount     | NUMERIC(12,2) | Final quotation amount                   |
| quotation_status | TEXT          | Draft, sent, accepted, rejected, expired |
| valid_until      | TIMESTAMPTZ   | Expiry date                              |
| issued_by        | UUID          | Administrator responsible                |
| created_at       | TIMESTAMPTZ   | Date created                             |
  
**Rules:**  
* An order may have multiple quotation versions.  
* Previous quotations must be preserved.  
* Updating a quotation creates a new version rather than silently overwriting the previous one.  
* The customer must accept the applicable quotation before the order proceeds to payment.  
## TABLE: payments  
Records payments made against orders.  

| Field | Data Type | Description |
| --------------------- | ------------- | ---------------------------------------------- |
| id | UUID | Primary key |
| order_id | UUID | References orders |
| quotation_id | UUID | References applicable quotation |
| amount | NUMERIC(12,2) | Amount paid |
| currency | TEXT | NGN |
| payment_method | TEXT | Bank transfer, online payment, pay on delivery |
| payment_status | TEXT | Pending, verified, failed, refunded |
| transaction_reference | TEXT | Payment transaction reference |
| payment_date | TIMESTAMPTZ | Payment date |
| verified_by | UUID | Administrator who verified payment |
| verified_at | TIMESTAMPTZ | Verification date |
| created_at | TIMESTAMPTZ | Record creation date |
  
**Rules:**  
* An order can have multiple payments.  
* Payments may be partial where MIEL approves.  
* Bank transfers require manual verification.  
* Only verified payments count as received funds.  
* Pay-on-delivery must be recorded appropriately when approved.  
* Payment records must not be silently deleted or altered to hide financial history.  
## TABLE: financial_documents  
Stores invoices and receipts.  

| Field | Data Type | Description |
| ---------------- | ------------- | ----------------------------------------- |
| id | UUID | Primary key |
| order_id | UUID | References orders |
| payment_id | UUID | Associated payment, nullable for invoices |
| document_number | TEXT | Unique document number |
| document_type | TEXT | INVOICE or RECEIPT |
| amount | NUMERIC(12,2) | Amount represented |
| payment_status | TEXT | Relevant payment status |
| document_version | INTEGER | Document version |
| storage_path | TEXT | Generated PDF storage path |
| issued_by | UUID | Administrator responsible |
| issue_date | TIMESTAMPTZ | Date issued |
| created_at | TIMESTAMPTZ | Record creation date |
  
**MIEL’s document rule:**  
* Small payments: issue receipts.  
* Large payments: issue invoices.  
The threshold separating small and large payments must be configurable by an authorised administrator. It must not be hard-coded into the application.  
**Financial document rules:**  
* An invoice communicates the amount payable.  
* A receipt confirms the amount actually received.  
* A receipt must only be generated for verified payments.  
* Every document must have a unique number.  
* Documents must be downloadable and printable.  
* Issued documents must remain available in the order history.  
* Corrections must preserve the original document and create an appropriate corrected version.  
* Partial payments must be reflected accurately.  
   
⸻  
   
## 6. DELIVERY AND FULFILMENT  
## TABLE: deliveries  
Stores delivery arrangements.  

| Field | Data Type | Description |
| ------------------ | ------------- | ----------------------------------------------- |
| id | UUID | Primary key |
| order_id | UUID | References orders |
| delivery_method | TEXT | Independent rider, dispatch company, collection |
| provider_name | TEXT | Rider or dispatch company |
| rider_name | TEXT | Rider name, if available |
| rider_phone | TEXT | Rider contact |
| delivery_fee | NUMERIC(12,2) | Delivery charge |
| delivery_status | TEXT | Pending, assigned, picked up, delivered, failed |
| dispatch_reference | TEXT | External dispatch reference |
| dispatched_at | TIMESTAMPTZ | Dispatch date |
| delivered_at | TIMESTAMPTZ | Delivery date |
| delivery_notes | TEXT | Internal notes |
| created_at | TIMESTAMPTZ | Record creation date |
  
The MVP uses manual delivery coordination.  
There is no requirement for:  
* A dedicated rider application.  
* Live GPS tracking.  
* Automatic dispatch integration.  
* Distance-based delivery calculations.  
## TABLE: order_status_history  
Preserves the history of order status changes.  

| Field           | Data Type   | Description               |
| --------------- | ----------- | ------------------------- |
| id              | UUID        | Primary key               |
| order_id        | UUID        | References orders         |
| previous_status | TEXT        | Previous status           |
| new_status      | TEXT        | New status                |
| changed_by      | UUID        | Administrator responsible |
| note            | TEXT        | Optional explanation      |
| created_at      | TIMESTAMPTZ | Change timestamp          |
  
This provides a record of how an order progressed from initial request to completion.  
   
⸻  
   
## 7. WEBSITE CONTENT AND BUSINESS SETTINGS  
## TABLE: site_content  
Stores editable website content.  

| Field        | Data Type   | Description                   |
| ------------ | ----------- | ----------------------------- |
| id           | UUID        | Primary key                   |
| content_key  | TEXT        | Unique content identifier     |
| title        | TEXT        | Content heading               |
| body         | TEXT        | Main content                  |
| image_url    | TEXT        | Associated image              |
| content_data | JSONB       | Additional structured content |
| is_published | BOOLEAN     | Visibility                    |
| updated_by   | UUID        | Administrator responsible     |
| updated_at   | TIMESTAMPTZ | Last update                   |
  
Examples:  
* Homepage introduction.  
* About MIEL.  
* Featured homepage content.  
* Collection descriptions.  
* Promotional announcements.  
## TABLE: business_settings  
Stores configurable business rules.  

| Field         | Data Type   | Description               |
| ------------- | ----------- | ------------------------- |
| id            | UUID        | Primary key               |
| setting_key   | TEXT        | Unique setting identifier |
| setting_value | JSONB       | Configured value          |
| description   | TEXT        | Explanation               |
| updated_by    | UUID        | Administrator responsible |
| updated_at    | TIMESTAMPTZ | Last update               |
  
Examples:  
* Financial document threshold.  
* Business contact details.  
* Default currency.  
* Order notification preferences.  
* Business operating information.  
Settings should be validated before being saved.  
   
⸻  
   
## 8. TABLE RELATIONSHIPS  
The main relationships are:  
**Administration**  
* One administrator has one admin profile.  
* One administrator can create multiple audit log records.  
**Products**  
* One category can contain multiple products.  
* One product can have multiple images.  
* One product can appear in multiple orders.  
**Customers and orders**  
* One customer can submit multiple orders.  
* One order belongs to one customer.  
* One order can contain multiple order items.  
**Experiences**  
* One order can have one associated gifting request.  
* One product can be associated with an ingredient release.  
* One customer can submit multiple challenge entries.  
**Finance**  
* One order can have multiple quotations.  
* One order can have multiple payments.  
* One order can have multiple financial documents.  
* A financial document may reference a payment.  
**Fulfilment**  
* One order can have delivery records.  
* One order can have multiple status-history records.  
   
⸻  
   
## 9. SECURITY AND ACCESS CONTROL  
MIEL must use Supabase Row Level Security (RLS).  
**Public customers**  
Customers should be able to:  
* View published products.  
* View active categories.  
* View published website content.  
* View active ingredient releases.  
* Submit order requests.  
* Submit gifting requests.  
* Submit challenge entries.  
Customers must not be able to:  
* Access the admin dashboard.  
* View other customers’ information.  
* View internal notes.  
* Change product prices.  
* Verify payments.  
* Change order statuses.  
* Issue financial documents.  
* Access private financial records.  
Public submissions should be processed through secure server-side operations rather than giving anonymous users unrestricted access to database tables.  
**Administrators**  
Authorised administrators can:  
* Manage products and categories.  
* View and manage orders.  
* Manage quotations.  
* Record and verify payments.  
* Manage invoices and receipts.  
* Coordinate deliveries.  
* Update website content.  
* Manage approved business settings.  
* View relevant audit records.  
**Security requirements**  
* Enable RLS on every exposed table.  
* Verify administrator access through trusted server-controlled records.  
* Never expose the Supabase service-role key in browser code.  
* Keep sensitive operations on the server.  
* Validate customer input.  
* Protect financial records and personal information.  
* Use private storage access for sensitive documents where appropriate.  
   
⸻  
   
## 10. STORAGE ARCHITECTURE  
Supabase Storage will hold uploaded and generated files.  
Suggested buckets:  
**miel-product-images**  
For:  
* Product photography.  
* Product galleries.  
* Category images.  
**miel-site-assets**  
For:  
* Homepage visuals.  
* Collection images.  
* Brand assets.  
* Campaign images.  
**miel-financial-documents**  
For:  
* Invoices.  
* Receipts.  
* Other financial documents.  
**miel-customer-submissions**  
For:  
* Any customer-uploaded files if that functionality is introduced and approved.  
Public images may use public access where appropriate.  
Financial documents and private customer submissions must use restricted access.  
   
⸻  
   
## 11. DATA VALIDATION AND BUSINESS RULES  
The database and server-side application must enforce important rules.  
1. Product prices cannot be negative.  
2. Order quantities must be greater than zero.  
3. Every order must have a unique reference.  
4. Every quotation must have a unique quotation number.  
5. Every invoice and receipt must have a unique document number.  
6. Payments cannot be marked verified without an authorised verification process.  
7. Receipts cannot represent unverified payments.  
8. Order totals must be calculated using trusted server-side logic.  
9. Historical order prices must not change when product prices are edited.  
10. Quotation versions must be preserved.  
11. Unpublished products must not appear in the public shop.  
12. Only authorised administrators can modify business settings.  
13. Financial documents must remain associated with their original orders.  
14. Customer submissions must not automatically become confirmed orders.  
15. Delivery fees must be confirmed by MIEL before being included in the final quotation.  
   
⸻  
   
## 12. RECOMMENDED APPLICATION DATA FLOW  
**Customer order flow**  
1. Customer visits the MIEL website.  
2. Customer browses products or a collection.  
3. Customer submits an order request.  
4. Next.js validates and processes the submission securely.  
5. Customer record is created or matched.  
6. Order and order-item records are created.  
7. Experience-specific information is saved where applicable.  
8. A unique order reference is generated.  
9. Customer receives an acknowledgement.  
10. The request appears in the admin dashboard.  
**Administrative order flow**  
1. Administrator opens the order.  
2. Reviews product availability and requested date.  
3. Confirms or declines the request.  
4. Arranges delivery or collection.  
5. Prepares a quotation.  
6. Customer accepts the quotation.  
7. Payment is recorded and verified where applicable.  
8. Appropriate financial documents are issued.  
9. Preparation begins.  
10. Order status is updated through fulfilment.  
11. Order is marked delivered or collected.  
12. Order is completed and retained in the database.  
   
⸻  
   
## 13. IMPLEMENTATION ORDER  
The recommended database implementation sequence is:  
**Phase 1 — Foundation**  
* Supabase project configuration.  
* Authentication.  
* Admin profiles.  
* Categories.  
* Products.  
* Product images.  
**Phase 2 — Customer Orders**  
* Customers.  
* Orders.  
* Order items.  
* Order status history.  
* Gifting requests.  
* Challenge entries.  
**Phase 3 — Finance**  
* Quotations.  
* Payments.  
* Financial documents.  
* Configurable business settings.  
**Phase 4 — Fulfilment**  
* Deliveries.  
* Delivery status management.  
**Phase 5 — Website Management**  
* Ingredient releases.  
* Site content.  
* Audit logs.  
Each phase should include schema validation, access-control testing and sample-data testing before moving forward.  
   
⸻  
   
## 14. FEATURES INTENTIONALLY EXCLUDED  
The MVP database will not initially include:  
* Customer account management.  
* Loyalty points.  
* Referral systems.  
* Subscription management.  
* Ingredient-level inventory.  
* Supplier management.  
* Automated dispatch integrations.  
* Rider accounts.  
* Live GPS tracking.  
* Advanced analytics.  
* AI recommendations.  
* Automated challenge scoring.  
* Multi-branch management.  
These can be introduced when actual business operations justify them.  
   
⸻  
   
## 15. FINAL ARCHITECTURE PRINCIPLE  
MIEL’s database should support the business, not dictate how the business must operate.  
The architecture must allow MIEL to introduce new products, seasonal releases, gifting experiences and custom food concepts without rebuilding the entire system.  
The priority is a secure, understandable and maintainable foundation that supports the approved MVP while leaving room for future development.  
  
