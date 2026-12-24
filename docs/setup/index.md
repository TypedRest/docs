# Setup

TypedRest is available for multiple platforms/languages. Please choose one of the following setup guides:

- [.NET (C#, VB.NET, F#, etc.)](dotnet.md)
- [Java / Kotlin](java.md)
- [Rust](rust.md)
- [TypeScript](typescript.md)

## Using an AI coding agent

If you use an AI coding agent, you can install the [`typedrest-client` skill](https://github.com/TypedRest/agent-skills) to teach it how to work with TypedRest. It sets up [code generation](../code-generation/index.md) when you have an OpenAPI document, checks and corrects the inferred endpoints, adds hand-written code for what the generator does not cover and scaffolds the project and its tests. Without a spec, it writes the endpoint tree by hand. It supports C#, Java, Kotlin, Rust and TypeScript.

Install it with the [`skills` CLI](https://github.com/vercel-labs/skills):

```
npx skills add TypedRest/agent-skills
```
