# Reportando Incidencias

1. No need to create an issue if you're [making a PR](#making-pull-requests) to fix it. Describe the issue in the PR, it's the same as an issue, but with higher priority!
2. Double-check that the issue still occurs with the latest version of Odoo Argentina (you can easily test following on [Odoo Argentina en 3 pasos](http://www.odooargentina.com/page/instalar-con-docker-all-in-one)). In the future you can also test it on [Odoo Argentina Runbot](http://runbot.odooargentina.com)
3. [Search](https://github.com/ingadhoc/odoo-argentina/issues) for similar issues before reporting anything
4. If you're not sure it's a bug, search in [Odoo Help](https://www.odoo.com/forum/1), [Odoo Argentina Help](http://www.odooargentina.com/forum/foro-odoo-argentina-1) or ask a question there to find out
5. If you're a programmer, try investigating/fixing yourself, and consider making a Pull Request instead
6. If you really think a new issue is useful, keep in mind that it will be treated with a much lower priority than a Pull Request or an [ADHOC SA](https://www.adhoc.com.ar) Customer support ticket

If later on you create a pull request solving an opened issue, do not forget to reference it in your pull request (e.g.: "This patch fixes issue #42").

When reporting an issue or creating a pull request, please **use the following template**:

```
**Quantity field is ignored in a sale order**

Impacted versions:
 
 - 8.0
 
Steps to reproduce:
 
 1. create a new sale order
 2. add a line with product 'Service', quantity 2, unit price 10.0
 3. validate the sale order
 
Current behavior:
 
 - Total price of 10.0
 
Expected behavior:
 
 - Total price of 20.0 (2 * 10 = 20)
```

For web or rendering issues, do not forget to specify the operating system and browser you are using.

Don't forget that a bug obvious to you may not be to others (maybe not using the same modules, etc.), don't neglect reproducing conditions !

Translating Odoo
----------------
See the dedicated [[Translations]] page.

Making Pull Requests
--------------------
1. Make sure you target the right branch
2. Keep your changes minimal, and strictly related to your issue (make other PRs if needed)
3. Match the style of the surrounding code, in terms of whitespace, wrapping, etc.
4. There are restrictions on the kind of [changes allowed in stable series](#what-does-stable-mean)
5. Explain **why** you are doing a change, not **what** (should be understandable from the diff)
6. TODO (not yet implemented) Do not use Pull Requests to update translations, this is done using an external system (See our [GitHub Transition](https://github.com/odoo/odoo/wiki/GitHub-Transition#translations) page for details) 
7. Minimal commits! Rebase and squash your changes whenever you modify your PR and before submitting
8. No conflicts! Rebase off the target branch just before submitting
9. Check on your PR that all tests are green

How can I translate Odoo in my language?
----------------------------------------
The translations are managed on a different platform than GitHub and synchronised periodically. Do not create pull requests to change the translations.
TODO

Meaning of labels
-----------------

- **blocked**: a fix or information from the author of the request is required before merging
- **confirmed**: issue was validated by qualification team
- **need review**: a second level of review is required
- **wishlist**: new feature, to discuss whether it will be integrated
- **RDWIP**: Internal pull request, work in progress (by Odoo R&D team)
- **OE**: pull request created to solve an Odoo enterprise ticket
