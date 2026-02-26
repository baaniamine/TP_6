# Système de Réservation de Salles — JPA / Optimistic Locking

A Java JPA project simulating concurrent room reservations with optimistic locking.

---

## 🎬 Demo Video

[![Watch the demo](https://img.youtube.com/vi/HiqVJ_T72xs/0.jpg)](https://youtu.be/HiqVJ_T72xs)

---

## Project Structure

```
com.example/
├── model/
│   ├── Utilisateur.java                  # User entity
│   ├── Salle.java                        # Room entity
│   └── Reservation.java                  # Reservation entity (@Version)
├── service/
│   ├── ReservationService.java           # Service interface
│   └── ReservationServiceImpl.java       # JPA implementation
├── ConcurrentReservationSimulator.java   # Main entry point (concurrency demo)
├── OptimisticLockingRetryHandler.java    # Retry logic with exponential backoff
└── App.java                              # Default Maven class (unused)
```

---

## Entities

### `Utilisateur`
Represents a user with `nom`, `prenom`, and a unique `email`.

### `Salle`
Represents a meeting room with a `nom` and `capacite` (capacity).

### `Reservation`
Links a `Utilisateur` to a `Salle` for a time slot (`dateDebut` → `dateFin`) with an optional `motif` (reason).
Uses `@Version` for **optimistic locking** to prevent data corruption on concurrent access.

---

## Key Feature: Optimistic Locking

The `Reservation` entity includes a `@Version` field managed by JPA. If two transactions attempt to modify the same reservation simultaneously, the second one throws an `OptimisticLockException` — preventing data corruption without using database-level locks.

---

## How the Simulation Works

1. **Data initialization** — 2 users, 1 room, and 1 reservation are created.
2. **Without retry** — Two threads read the same reservation (same version) and both try to update it. The second thread fails with an `OptimisticLockException`.
3. **With retry** — The `OptimisticLockingRetryHandler` catches the conflict, re-fetches the latest version, and retries the operation (up to 3 times, with exponential backoff: 100ms × attempt number).

---

## Requirements

- Java 10+ (`var` keyword used for local type inference)
- JPA 2.x (e.g., Hibernate)
- A configured `persistence.xml` with persistence unit `optimistic-locking-demo`

---
