<p align="center">
    <a href="https://github.com/lupaxa-web-toolbox">
        <img src="https://raw.githubusercontent.com/the-lupaxa-project/brand-assets/master/logos/organisations/web-toolbox/readme-logo.png" alt="Web Toolbox" />
    </a>
</p>

<h1 align="center">jAntiscrape</h1>

jAntiscrape is a jQuery plugin that keeps an email address, a phone number, or a postal address out of the raw HTML. The page contains an empty element. After the page finishes loading, the plugin writes the value into that element.

The caller passes the value in pieces, so the complete email, number, or address is not in the page source. A scraper that only reads the HTML never sees it. A client that runs JavaScript still does.

An email is a `mailto` link by default. A phone number is a `tel` link by default. An address is plain text, one line under the next. `kind` defaults to `email`, so an existing email call stays valid.

## How to Use

Include jQuery, then `js/jantiscrape.js`.

```html
<div id="email"></div>
<div id="phone"></div>
<div id="office"></div>

<script src="jquery.js"></script>
<script src="js/jantiscrape.js"></script>
<script>
  $(function () {
    $("#email").jantiscrape({
      user: "name",
      domain: "example.com",
      linktext: "Email us"
    });

    $("#phone").jantiscrape({
      kind: "phone",
      groups: ["020", "7946", "0958"],
      separator: " ",
      linktext: "Call us"
    });

    $("#office").jantiscrape({
      kind: "address",
      lines: ["Acme Ltd", "12 High Street", "London", "SW1A 1AA"]
    });
  });
</script>
```

Set `tel` to false to write the joined number as text and skip the link. `linktext` is ignored in that case.

```javascript
$("#phone").jantiscrape({
  kind: "phone",
  groups: ["020", "7946", "0958"],
  tel: false
});
```

The same call fills every element in the jQuery collection.

## Options

| Option      | Default   | Purpose                                                                                           |
| ----------- | --------- | ------------------------------------------------------------------------------------------------- |
| `kind`      | `"email"` | `email`, `phone`, or `address`. Phone and address must set this.                                  |
| `user`      | empty     | Email. The part of the address before `@`. Required for email.                                    |
| `domain`    | empty     | Email. The part of the address after `@`. Required for email.                                     |
| `mailto`    | `true`    | Email. Wrap the text in a `mailto` link when true.                                                |
| `groups`    | empty     | Phone. The pieces of the number, in order. Required for phone.                                    |
| `separator` | a space   | Phone. Text placed between the groups, not before or after them.                                  |
| `tel`       | `true`    | Phone. Wrap the text in a `tel` link when true. The link target is `tel:` plus the joined number. |
| `lines`     | empty     | Address. The lines, in order. A business name is just another line. Required for address.         |
| `linktext`  | empty     | Email and phone. Visible link text. Used only when that kind's link is on.                        |

Each kind reads only its own options. Email ignores `groups`, `separator`, `lines`, and `tel`. Phone ignores `user`, `domain`, `mailto`, and `lines`. Address ignores every option except `lines`.

When a required piece is missing, the list is empty, or a piece is empty or only whitespace, the element text is `Invalid Configuration`. No link and no line break is written.

Omitting `kind` on a phone or address is treated as email and fails the same way. An unknown `kind` does too.

When `mailto` or `tel` is false, the element text is the joined value itself.

<a href="https://github.com/the-lupaxa-project">
    <img src="https://raw.githubusercontent.com/the-lupaxa-project/brand-assets/master/logos/components/footer-for-child-orgs.svg" alt="The Lupaxa Project Footer" width="100%" />
</a>
