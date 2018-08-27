The public profile is an IPLD formatted ipfs object that contains the public information about the user such as name and picture. We use the Profile scheme from <http://schema.org/>, with extensions by [Blockstack](https://github.com/blockstack/blockstack.js/tree/master/src/profiles), and using IPLD links. We start with just the items `name` and `image`. Note that the `image` field is an array.

```js
{
  "@context": "http://schema.org/",
  "@type": "Person",
  "name" : "Christian",
  "image" : [{"@type": "ImageObject", "contentUrl": {"/" : "QmXXXX"}}].
}
```