# Booklify

## Booking payment integration

# ERD
``` mermaid
erDiagram
	direction TB
	Customer {
		uuid customer_id PK ""  
	}

	Preferred_Payment_Setting {
		uuid preferred_payment_setting_id  "UUID v7"  
		uuid customer_id FK ""  
		uuid payment_integration_configuration_id FK ""  
	}

	Payment_Integration_Configuration {
		uuid payment_integration_configuration_id PK "UUID v7"  
		string payment_integration_configuration_name  ""  
		string payment_integration_configuration_payment_type  ""  
		jsonb payment_integration_configuration_details  ""  
	}

	Booking {
		uuid booking_id PK ""  
	}

	Transaction {
		uuid transaction_id PK "UUID v7"  
		number transaction_provider_code  ""  
		number transaction_number  ""  
		uuid booking_id FK ""  
		uuid transaction_status_id FK ""  
		double transaction_amount  ""  
		datetime transacion_date  ""  
	}

	Transaction_Status {
		uuid payment_status_id PK "UUID v7"  
		string payment_status_code  ""  
	}


	Customer||..o{Preferred_Payment_Setting:"has"
	Payment_Integration_Configuration||..o{Preferred_Payment_Setting:"configures"
	Booking||..o{Transaction:"has"
	Transaction_Status||..o{Transaction:"classifies"
```

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant API as booking payment service
    participant DB as Database
    participant Gateway as Payment gateway

    Customer->>API: Start checkout for a due
    API->>DB: Check due, customer, and payment status
    API->>Gateway: Create checkout / intention / transaction
    Gateway-->>API: Checkout URL and provider reference
    API->>DB: Save PENDING payment and link it to the due
    API-->>Customer: Return checkout URL
    Customer->>Gateway: Open checkout and pay
    Gateway->>API: Send payment webhook
    API->>API: Verify callback and match local payment
    API->>DB: Update payment and due when confirmed
    Gateway-->>Customer: Redirect after checkout
    Customer->>API: Open return endpoint
    API-->>Customer: Show payment result

```

### Stripe

`POST /stripe/dues/{dueId}/checkout` creates a Checkout Session and returns its URL. If that due already has a live Stripe session, the service returns the existing URL. The successful Checkout redirect goes to `/stripe/success?session_id=...`; leaving Checkout goes to the current `/stripe/cancle` route. Leaving Checkout is not treated as a failed charge.

Stripe sends events to `POST /stripe/webhook`. The service verifies the signature first, then uses Checkout Session events to record paid, pending, failed, or expired attempts. `payment_intent.payment_failed` is acknowledged without closing the due. The success endpoint retrieves the Session from Stripe and shows Stripe's status alongside the local status; it may show that the webhook has not updated the database yet.
