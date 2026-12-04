---
'@jetronticket/api': minor
---

Add `listPaymentProviders` and a `paymentProvider` option on `createReservation` and `createOrder`, with the provider used returned on the reservation. `listTickets` accepts `dateFrom`, `dateTo`, `minPrice`, `maxPrice`, `status`, `isGroup`, `isCombo` and `isRsvp` filters.
