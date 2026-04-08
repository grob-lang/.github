# Grob Language

**A statically typed scripting language that a hobbyist can learn and a developer can trust.**

Grob is a scripting language with C-style syntax, type inference, and first-class file system operations. Static typing without ceremony. Built for the gap that Go, PowerShell, and Python all miss.

```grob
param source:  string
param dry_run: bool = false

for file in fs.list(source) {
  dest := "${file.date.year}/${file.date.month}"
  if (!dry_run) file.moveTo(dest)
}
```

---

🌐 [grob-lang.dev](https://grob-lang.dev) &nbsp;·&nbsp; 🚧 In active design and early implementation
