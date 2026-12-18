## Output

```text
An unquoted COPY source expanded to an empty string and will copy the source root
```

## Description

When an unquoted source in a shell-form `COPY` expands to an empty string,
BuildKit resolves it to the root of the build context or the source selected
by `--from`. This can copy files you didn't intend to include.

The check skips JSON-form instructions and quoted source paths. Quoting an
empty variable does not prevent copying the root. Use a non-empty default or
require a value with `${FILE:?FILE is required}`.

## Examples

❌ Bad: an empty build argument selects the entire context.

```dockerfile
FROM scratch
ARG FILE=""
COPY $FILE /out/
```

✅ Good: provide a fallback when the argument is empty or unset.

```dockerfile
FROM scratch
ARG FILE
COPY ${FILE:-app.conf} /out/
```

✅ Good: use `.` to copy the context explicitly.

```dockerfile
FROM scratch
COPY . /out/
```
