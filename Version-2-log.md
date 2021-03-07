# Roadmap

## Intro

_7-03-2021_

Version 2 of ReceiptScan is focused on migrating the old implementation in Jetpack Compose and Coroutines, with feature parity with version 1. This migration should solve some bugs from V1 and create a better experience overall, without weird UI behaviours. As a result of the migration, the app should be split in multiple modules.

The broad goals and roadmap is:

1. Implement the full UI that works with dummy state and logic in Jetpack Compose;
2. Split the old module in multiple modules so that the old logic can be reused in the Jetpack Compose module;
3. Create a coroutine adapter and integrate the old implementation with the Jetpack Compose UI via coroutines;
4. Put together the whole v2 app;


