# Blazed HTML Standards
1. Semantic HTML


## Semantic HTML
With semantic HTML comes purpose-based rules for when to use what. In these standards, a common HTML body should look like:
```html
<body>
 <header>
  <nav> ... </nav>
 </header>
 <main>
  ...
 </main>
 <section>
  ...
 </section>
 <footer>
  ...
 </footer>
</body>
```
Whereas:
* &lt;section>, &lt;header>, &lt;footer> must NEVER be used in any place other than the "root" of the body.
* &lt;article> may be used to denote a common component, different from a &lt;div>
