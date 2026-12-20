# awesome-deno

Deno resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.deno.com](https://docs.deno.com/)
- [jsr.io](https://jsr.io/)
- [denoland/deno](https://github.com/denoland/deno)
- [hono.dev](https://hono.dev/)

## Practical comparison

Read an explicit fixture and serve an aggregate. Test startup when access to the fixture is absent.

Compare a native HTTP handler and a portable router for dependency count.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
