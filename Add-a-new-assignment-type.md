> ⚠️ This page is still a WIP! Please don't take it at face value yet.

Due to the tech stack, adding a new assignment can be a bit boilerplaty and confusing. However, thanks to the overhead, the assignment will integrate fairly seamlessly into the existing framework. This wiki page is meant to carry you through the steps that you need to take.

## Files to create
At the end of this process, the newly created files should look something like this:

```
libs/assignments/do-a-backflip
├── frontend
│   ├── README.md
│   ├── jest.config.ts
│   ├── project.json
│   ├── src
│   │   ├── index.ts
│   │   ├── lib
│   │   │   ├── assignment-process
│   │   │   │   ├── do-a-backflip-assignment-process.component.html
│   │   │   │   ├── do-a-backflip-assignment-process.component.spec.ts
│   │   │   │   └── do-a-backflip-assignment-process.component.ts
│   │   │   ├── config-form
│   │   │   │   ├── do-a-backflip-config-form.component.html
│   │   │   │   ├── do-a-backflip-config-form.component.spec.ts
│   │   │   │   └── do-a-backflip-config-form.component.ts
│   │   │   ├── do-a-backflip-assignment-for-frontend.ts
│   │   │   └── feedback
│   │   │       ├── do-a-backflip-feedback.component.html
│   │   │       ├── do-a-backflip-feedback.component.spec.ts
│   │   │       └── do-a-backflip-feedback.component.ts
│   │   └── test-setup.ts
│   ├── tsconfig.json
│   ├── tsconfig.lib.json
│   └── tsconfig.spec.json
└── shared
    ├── jest.config.ts
    ├── project.json
    ├── src
    │   ├── index.ts
    │   └── lib
    │       ├── do-a-backflip-assignment.spec.ts
    │       └── do-a-backflip-assignment.ts
    ├── tsconfig.json
    ├── tsconfig.lib.json
    └── tsconfig.spec.json
```

1. Create the shared library. This command contains `--dry-run`, which means it will show you what changes it *would* make without *actually* doing anything. Make sure this looks good to you and then run the command without `--dry-run`.
 ```sh
 npx nx g @nx/js:library \
   --name=do-a-backflip-shared \
   --unitTestRunner=jest \
   --directory=libs/assignments/do-a-backflip/shared \
   --importPath=@stochus/assignments/do-a-backflip/shared \
   --minimal=true \
   --projectNameAndRootFormat=as-provided \
   --tags=scope:shared \
   --buildable=false \
   --no-interactive \
   --dry-run
  ```
2. foobar