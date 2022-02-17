By default, pullpreview instances will use a domain name such as `pr15-my-beautiful-code-1-2-3-4.my.pullpreview.com` domain.

If you wish to use a custom domain instead (e.g. `pr15-my-beautiful-code-1-2-3-4.pullpreview.domain.com`), you can do so by:

* add an `NS` record for `pullpreview.domain.com` pointing to `xip.pullpreview.com`
* add the `dns` [[input]](Inputs) parameter in your workflow file to indicate the domain you want to use:

```yaml
with:
  dns: pullpreview.domain.com
```

That's it!