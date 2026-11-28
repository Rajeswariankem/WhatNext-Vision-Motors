
# WhatsNext Vision Motors
### Shaping the Future of Mobility with Innovation and Excellence

A Salesforce CRM application designed to manage vehicle sales, customers, dealers, inventory, test drives, and service requests.

The project uses Salesforce automation and Apex programming to simplify business operations and reduce manual work.

## Project Overview

WhatsNext Vision Motors is a Salesforce-based vehicle management system that helps automobile businesses manage their daily operations in one place.

The application maintains vehicle and customer information, manages vehicle orders, assigns dealers automatically, validates vehicle stock, and supports test drive and service request management.

## Objectives

- Manage vehicle inventory and stock information.
- Maintain customer and dealer records.
- Manage vehicle orders and order status.
- Automatically assign dealers based on customer location.
- Validate vehicle stock during order processing.
- Automate test drive reminders.
- Process vehicle order records using Batch Apex.
- Schedule background processing using Scheduled Apex.

## Features

### 1. Vehicle Management
- Store vehicle name, model, price, and stock quantity.
- Maintain vehicle status and dealer information.
- Manage vehicle inventory records.

### 2. Customer Management
- Store customer details such as name, email, phone number, and address.
- Maintain customer information for orders and test drives.

### 3. Dealer Management
- Maintain dealer details and location.
- Store dealer contact information.
- Connect dealers with vehicle and order records.

### 4. Vehicle Order Management
- Create and manage vehicle orders.
- Track order status: Pending, Confirmed, Delivered, and Canceled.
- Connect orders with customers, vehicles, and dealers.

### 5. Automatic Dealer Assignment
- Uses a Record-Triggered Flow on Vehicle Order.
- Runs when an order meets the configured Pending status condition.
- Retrieves customer information.
- Searches for a dealer with a matching city.
- Automatically populates the Dealer lookup on the order.

> Dealer assignment is based on matching city values, not geographical distance.

### 6. Stock Validation
- Uses Apex Trigger and Handler logic.
- Validates vehicle stock during order processing.
- Prevents orders that exceed available stock.
- Supports accurate inventory management.

### 7. Test Drive Management
- Create and manage test drive records.
- Store customer, vehicle, test drive date, and status.
- Uses a Scheduled Flow to send reminders before scheduled test drives.

### 8. Service Request Management
- Maintain customer vehicle service requests.
- Track service details, issue descriptions, and service status.

### 9. Batch Apex
- Uses the `VehicleOrderBatch` class.
- Processes Vehicle Order records in batches.
- Supports background processing of records.

### 10. Scheduled Apex
- Uses the `VehicleOrderBatchScheduler` class.
- Schedules the execution of the batch class.
- Supports automated background processing.

## Salesforce Data Model

The project contains the following custom objects:

| Object | Purpose |
|---|---|
| `Vehicle__c` | Stores vehicle and inventory details |
| `Vehicle_Dealer__c` | Stores dealer information |
| `Vehicle_Customer__c` | Stores customer information |
| `Vehicle_Order__c` | Manages vehicle orders |
| `Vehicle_Test_Drive__c` | Manages test drive appointments |
| `Vehicle_Service_Request__c` | Manages service requests |

### Object Relationships

- Vehicle Order → Vehicle Customer
- Vehicle Order → Vehicle
- Vehicle Order → Vehicle Dealer
- Vehicle Test Drive → Vehicle Customer
- Vehicle Test Drive → Vehicle
- Vehicle Service Request → Vehicle Customer
- Vehicle Service Request → Vehicle

These relationships help connect business records and maintain organized data.

## Technologies Used

| Technology | Usage |
|---|---|
| Salesforce CRM | Application platform |
| Salesforce Lightning | User interface |
| Custom Objects | Business data management |
| Lookup Relationships | Connecting records |
| Record-Triggered Flow | Automatic dealer assignment |
| Scheduled Flow | Test drive reminders |
| Apex Trigger | Stock-related logic |
| Apex Handler | Business logic implementation |
| Batch Apex | Batch processing of Vehicle Orders |
| Scheduled Apex | Scheduling batch execution |
| SOQL | Retrieving Salesforce records |
| Developer Console | Apex development and debugging |

## Automation Workflows

### Automatic Dealer Assignment

1. A Vehicle Order is created with Pending status.
2. The Record-Triggered Flow starts.
3. The flow retrieves the customer record.
4. The customer's city is compared with dealer location.
5. The matching dealer is retrieved.
6. The Dealer lookup field on the Vehicle Order is updated.

### Stock Validation

1. A Vehicle Order is processed.
2. The Apex Trigger invokes the handler.
3. The handler checks available vehicle stock.
4. If stock is insufficient, the order is prevented from proceeding.
5. Stock is updated according to the implemented order-processing logic.

### Batch Processing

1. The batch class selects the required Vehicle Order records.
2. The `execute()` method processes records in batches.
3. The `finish()` method runs after processing is completed.
4. The job status can be monitored in Salesforce Apex Jobs.

### Scheduled Processing

1. The Scheduled Apex job runs at the configured time.
2. The scheduler invokes `VehicleOrderBatch`.
3. The batch class processes the selected records.
4. The execution can be monitored through Salesforce Setup.

## Testing

The project was tested using sample Salesforce records.

Testing includes:

- Creating and viewing vehicle records.
- Creating customer and dealer records.
- Creating vehicle orders.
- Verifying automatic dealer assignment.
- Testing stock validation.
- Checking test drive reminder configuration.
- Executing and monitoring Batch Apex.
- Verifying scheduled job configuration.

### Automatic Dealer Assignment – Test Result

A Pending Vehicle Order was created for a customer whose city matched a dealer's location.

The Dealer Assignment Flow successfully retrieved the matching dealer and populated the Dealer lookup field on the Vehicle Order.

**Result: Passed**

## How to Explore the Project

1. Log in to your Salesforce Developer Org or configured Salesforce environment.
2. Open the WhatsNext Vision Motors app.
3. Navigate through the Vehicle, Dealer, Customer, Vehicle Order, Test Drive, and Service Request tabs.
4. Create sample records to test the business processes.
5. Check configured Flows under Setup → Flows.
6. View Apex classes and triggers through Developer Console or Setup.
7. Monitor batch and scheduled jobs under Setup.

## Future Enhancements

- Integrate WhatsApp notifications for order updates.
- Add email notifications for vehicle order status changes.
- Improve dealer selection using distance-based location logic.
- Add advanced reports and dashboards for business analysis.
- Enhance inventory tracking and sales analytics.

## Project Information

- **Project Name:** WhatsNext Vision Motors
- **Platform:** Salesforce CRM
- **Project Type:** Vehicle Sales and Inventory Management
- **Development Focus:** Salesforce Administration, Automation, and Apex Development

## Author

Developed as a Salesforce CRM project to demonstrate practical knowledge of Salesforce objects, relationships, automation, and Apex programming.
