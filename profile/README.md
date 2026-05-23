# Grob Language

**A statically typed scripting language that a hobbyist can learn and a developer can trust.**

Grob is a scripting language with C-style syntax, type inference, and first-class file system operations. Static typing without ceremony. Built for the gap that Go, PowerShell, and Python all miss.

```grob
// organise downloads by year/month
param source: string
param dryRun: bool = false

for file in fs.list(source) {
    dest := path.join(source, file.modified.year.toString(), file.modified.format("MMMM"))
    if (!dryRun) {
        fs.ensureDir(dest)
        file.moveTo(dest)
    }
}
```

---

🌐 [grob-lang.dev](https://grob-lang.dev) &nbsp;·&nbsp; 🚧 In active design and early implementation
