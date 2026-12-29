# B13 Umami Statistics for the TYPO3 Backend

This extension adds a backend module to the web main module.

To enable statistics for a site the corresponding umami URL has to be set in the site configuration.

```
umami_statistic_url: '<sharing url>'
```

To allow backend users to view the statistics, they need access to the module as well as the root pages.

If a user does not have direct access to a root page you can also allow additional root pages via a comma separated list 
using UserTS:

```
umami.allowedRootPages = rootPageId_1,rootPageId_2
```

## Credits

This extension is maintained by [b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=umami), Stuttgart, Germany.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=umami)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
