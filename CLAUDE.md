
Use bun for package management and development.
Always
- `Bun.file` over `fs` for file operations.
- when using Bun file and Bun write to write you do not need to create directories first, it will create them for you.
- `import.meta.dir` over `__dirname` for module directory paths.
- `await Bun.file(name).exists()` over `fs.existsSync` for checking file existence.
- `src/background/${name}` of `join(src, background, name)` for file paths in background scripts, and similarly for other directories.
- readonly properties as default, only use mutable properties when necessary.
- use `as const` where possible.
- import with ts extensions, e.g. `import { build } from "./build.ts"`.
- create a separate type declarations and export them, e.g. `export type StaticFile = readonly [source: string, destination: string];` and then use `StaticFile` in the code.
- place type declarations at the top of the file, after imports but before any code.
- when writing scripts, export the main function and call it in an `if (import.meta.main)` block, instead of calling it directly at the bottom of the file. This allows the function to be imported and used in other scripts without executing immediately.
- use lucide for any icons or graphics, no react.
- use
  ```
  await Bun.$`mkdir -p ${directory}`
  ```
  instead of fs.mkdirSync.

Whenever done
- run `bunx tsc --noEmit` to check for type errors.
- run `bunx biome check` to lint the code.
- update USER_GUIDE.md if there are any user-facing changes.
