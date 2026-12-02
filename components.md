```mermaid
classDiagram
    direction TB

    namespace TutorPlatform {
        class WebClient {
            <<component>>
            +renderUI()
            +sendRequests()
        }

        class APIGateway {
            <<component>>
            +routeRequest()
            +validateJWT()
        }

        class IAuthAPI {
            <<interface>>
            +register()
            +login()
            +oauthCallback()
        }
        class ICatalogAPI {
            <<interface>>
            +searchTutors()
            +getTutorProfile()
        }
        class IBookingAPI {
            <<interface>>
            +createBooking()
            +cancelBooking()
        }
        class IPaymentAPI {
            <<interface>>
            +initPayment()
        }
        class IPaymentWebhook {
            <<interface>>
            +handleCallback()
        }
        class INotificationSender {
            <<interface>>
            +sendBookingConfirmation()
        }
        class IDataRepository {
            <<interface>>
            +findById()
            +saveEntity()
            +updateStatus()
        }

        class AuthService {
            <<component>>
        }
        class CatalogService {
            <<component>>
        }
        class BookingService {
            <<component>>
        }
        class PaymentService {
            <<component>>
        }
        class NotificationService {
            <<component>>
        }

        class DataAccessLayer {
            <<component>>
        }

        class PostgreSQL {
            <<database>>
            Student
            Tutor
            Subject
            Lesson
        }
    }

    namespace ExternalSystems {
        class OAuthProvider {
            <<external system>>
        }
        class PaymentGateway {
            <<external system>>
        }
        class NotificationProvider {
            <<external system>>
        }
    }

    %% Клієнтський рівень
    WebClient ..> APIGateway : HTTPS / REST

    %% Маршрутизація (Required)
    APIGateway ..> IAuthAPI : uses
    APIGateway ..> ICatalogAPI : uses
    APIGateway ..> IBookingAPI : uses

    %% Реалізація інтерфейсів сервісами (Provided)
    AuthService ..|> IAuthAPI : provides
    CatalogService ..|> ICatalogAPI : provides
    BookingService ..|> IBookingAPI : provides
    PaymentService ..|> IPaymentAPI : provides
    PaymentService ..|> IPaymentWebhook : provides
    NotificationService ..|> INotificationSender : provides
    DataAccessLayer ..|> IDataRepository : provides

    %% Міжсервісні залежності (Required)
    BookingService ..> IPaymentAPI : uses
    BookingService ..> INotificationSender : uses

    %% Доступ до даних (Required)
    AuthService ..> IDataRepository : uses
    CatalogService ..> IDataRepository : uses
    BookingService ..> IDataRepository : uses
    PaymentService ..> IDataRepository : uses

    %% База даних
    DataAccessLayer --> PostgreSQL : TCP / SQL

    %% Зовнішні інтеграції
    AuthService ..> OAuthProvider : OAuth 2.0
    PaymentService ..> PaymentGateway : HTTPS / API
    PaymentGateway ..> IPaymentWebhook : Webhook (POST)
    NotificationService ..> NotificationProvider : SMTP / Push
```
