# Frontend Architecture

## Modules

We will divide our codebase into seperate modules. Each module encompasses a feature or a group of similar features. For example, for our Calendar application, we can have the following modules:

- **configuration**: Contains all code related to the configuration feature of calendars.
- **notification**: Contains all code related to the event notification feature.
- **search**: Contains all code related to the event search feature.
- **calendar-view**: Contains all code related to the calendar view feature.
- **planning-view**: Contains all code related to the planning view feature.
- etc.

Furthermore, there is always a **core** module by default. This module has code related to the core functionalities that are shared and used across all modules. Such core functionalities are:

- Internalization (i18n)
- Timezone
- HTTP Client/DAV Client
- Utilities
- Shared components
- etc.

![Basic Module Relationship](https://i.imgur.com/4LUtdqH.png)

A module can also know of another module. For example, the **calendar-view** module will need to know of the **configuration** module to get the configurations/settings of even display (e.g. whether or not declined events should be hidden).

## Code structure inside a module

The code structure inside a module will follow [the architecture introduced in this article](https://dev.to/quochuytlbk/a-different-approach-to-frontend-architecture-38d4). When applied to our Calendar application, it looks like this:

![Frontend Architecture](https://i.imgur.com/1U61zBV.png)

**Notes:**

- **Presentation:** This layer is basically made of UI components, which are Vue SFcs. The Presentation Layer is directly coupled to the Application Layer.
- **Application:** This layer contains application logic. It knows of the Domain Layer and the Infrastructure Layer. This layer is implemented via Vue Hooks.
- **Domain:** This layer is for domain/business logic. Only business logic lives in the Domain layer, so there is just pure JavaScript/TypeScript code with no frameworks/libraries whatsoever here.
  - Domain Services: A class with methods for business logic (e.g. getting event notifications for a user).
  - Entity: An entity in business logic (e.g. a `EventNotification` TS interface/type that describes the properties of an event notification object).
  - Repository Interfaces: TS interfaces that the Repository implementations in the Infrastructure Layer will follow.
- **Infrastructure:** This layer is responsible for communications with the outside world (sending requests/receiving responses) and storing local data.
  - Repository: A class which implements the Repository Interfaces defined in the Domain Layer. It will call the HTTP Facade to send requests and receive responses and call the Store Facade to store local data.
  - HTTP Facade: A class with methods to send requests and receive responses. It will use the DAV Client library to do so.
  - Store Facade: A class with methods to interact with the local store which is Vuex. **It's important that you understand the Facade Pattern** (read about it [here](https://refactoring.guru/design-patterns/facade)).

Let's say we have a use case called "Fetch Event Notifications", here's the sequence diagram that depicts the steps and interactions between all the parts inside each layer for this use case:

![Sequence Diagram Example](https://i.imgur.com/3oR7dx7.png)

## Interactions between modules

As mentioned before, there can be inter-module interactions (interactions between modules):

![Interactions Between Modules](https://i.imgur.com/CUOiN56.png)

## Folder Structure

The frontend codebase will strictly follow the following folder structure:

```
├─ src/
│  ├─ assets/
│  │  ├─ Asset1.png
│  │  ├─ favico.ico
│  │  ├─ ...
│  ├─ modules/
│  │  ├─ core/
│  │  │  ├─ presentation/
│  │  │  │  ├─ components/
│  │  │  │  │  ├─ CButton.vue
│  │  │  │  │  ├─ CPopover.vue
│  │  │  │  │  ├─ ...
│  │  │  │  ├─ icons/
│  │  │  │  │  ├─ ErrorIcon.vue
│  │  │  │  │  ├─ NotificationsIcon.vue
│  │  │  │  │  ├─ ...
│  │  │  ├─ application/
│  │  │  │  ├─ ...
│  │  │  ├─ domain/
│  │  │  │  ├─ ...
│  │  │  ├─ infrastructure/
│  │  │  │  ├─ http/
│  │  │  │  │  ├─ core.http.dav.client.ts
│  │  │  │  │  ├─ core.http.fetch.client.ts
│  │  │  │  ├─ ...
│  │  │  ├─ utils/
│  │  │  │  ├─ date.ts
│  │  │  │  ├─ ...
│  │  ├─ notification/
│  │  │  ├─ presentation/
│  │  │  │  ├─ components/
│  │  │  │  │  ├─ CalNotification/
│  │  │  │  │  │  ├─ CalNotification.vue
│  │  │  │  │  │  ├─ CalNotificationItem.vue
│  │  │  │  │  │  ├─ ...
│  │  │  │  │  ├─ ...
│  │  │  ├─ application/
│  │  │  │  ├─ useEventNotifications.ts
│  │  │  │  ├─ ...
│  │  │  ├─ domain/
│  │  │  │  ├─ entity/
│  │  │  │  │  ├─ EventNotification.ts
│  │  │  │  ├─ notification.repository.interface.ts
│  │  │  │  ├─ notification.service.ts
│  │  │  ├─ infrastructure/
│  │  │  │  ├─ http/
│  │  │  │  │  ├─ notification.http.ts
│  │  │  │  ├─ store/
│  │  │  │  │  ├─ vuex/
│  │  │  │  │  │  ├─ notification.store.vuex.ts
│  │  │  │  │  │  ├─ ...
│  │  │  │  │  ├─ notification.store.ts
│  │  │  │  ├─ notification.repository.ts
...
```
