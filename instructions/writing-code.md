# Writing code

- Follow the conventions of the surrounding code.
- Keep one function per file. Every file does only one thing.
- Build reusable functions and components, and use them.
- Before creating anything, search for something that already serves the same purpose. If it is reusable, use it. If it is not, create a reusable version and use it in both places. Include that change in the plan.
- Prefer the simplest production-grade solution that meets the need. Do not add options or abstractions for imagined future use.
- Give functions simple, searchable names. Use the plain words someone would search for when looking for that behaviour, so existing functions are easy to find.
- Above every function, add an explanation of what it is, why it exists and how to use it. Inside functions, comment on why, not what.
- Validate input at system boundaries, and enforce permissions on the server.
- Handle errors deliberately. Do not swallow them silently.
- Add a dependency only when it is clearly worth it, and say why.
- Check the documentation for the installed version of a library instead of relying on memory.
