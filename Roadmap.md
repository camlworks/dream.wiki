# Web Roadmap

Lists needed improvements to Dream and the OCaml ecosystem for OCaml to be practically useful for Web programming.

## Authentication

Today's websites use password login, social login, and two-factor authentication.

- ❌ Password login.
  - 👎 Currently, people have to [roll their own solutions](https://gist.github.com/thangngoc89/6e79bf44597476c5b3874a4fb4b38959).
  - ✔️ Argon2 is the recommended hash function for password storage these days. [ocaml-argon2](https://github.com/Khady/ocaml-argon2) binds to its C implementation.
    - ❌ [ocaml-argon2](https://github.com/Khady/ocaml-argon2) recently [failed to build on Mac](https://discord.com/channels/235176658175262720/235200837608144898/859491942111248394), required porting, and just needs a look.
  - ❌ We need all the helpers around Argon2, such as the actual login flow, registration, recovery, etc.

- ❌ Social login.
  - 👎 Is basically not ever done by people in OCaml.
  - ✔️ [ocaml-oidc](https://github.com/ulrikstrid/ocaml-oidc) implements [OpenID Connect](https://en.wikipedia.org/wiki/OpenID), used by most social logins, such as Gmail.
    - ❌ We need to test actually connecting to the various social login providers and work out all the quirks.
  - ❌ Providers such as GitHub implement a bare OAuth2 login process. We need to factor OAuth2 out of [ocaml-oidc](https://github.com/ulrikstrid/ocaml-oidc).
  - ❌ Facebook has its own Facebook Connect. We need to implement this.

- ❌ Two-factor authentication.
  - 👎 Does not exist in OCaml in the form most commonly found on the Web.
    - ✔️ [u2f](https://github.com/roburio/u2f) implements U2F, which requires specialized devices.
  - ✔️ [qrc](https://github.com/dbuenzli/qrc) implements QR code generation.
  - ❌ Implement TOTP, the most common 2FA method besides SMS.
  - ❌ Make sure the implementation has an API that matches an expected API for SMS and U2F 2FA.
  - ❌ Integrate TOTP with QR code generation, as commonly used on the Web.

## HTTPS

- ✔️ HTTPS itself is well-supported in OCaml.
- ✔️ Practical use of HTTPS by small-to-medium groups requires Let's Encrypt, implemented by [ocaml-letsencrypt](https://github.com/mmaker/ocaml-letsencrypt).
- ❌ ocaml-letencrypt needs to be adapted to Dream and made easy to use.
