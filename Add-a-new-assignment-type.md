Due to the use of NX and Angular, there is quite some boilerplate required to create a new assignment. To simplify this task, an NX generator has been created. You can find the code under `libs/nx-plugin-plugin/src/generators/assignment`. In order to generate a `DoABackflipAssignment`, you can `cd` into stochus' root directory and run

```sh
npx nx g @stochus/nx:assignment do-a-backflip
```

This should generate
1. A new base assignment with DTOs for the assignment configuration and the assignment completion data
2. A new frontend assignment with components for the config form, the assignment process, and feedback.

It should also add the base assignment to the backend service and the frontend assignment to the frontend service. The new assignment should have complete and functional test coverage.