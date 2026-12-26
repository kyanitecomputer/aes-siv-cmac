# aes-siv-cmac

AES-SIV-CMAC ([RFC 5297](https://www.rfc-editor.org/rfc/rfc5297)) for Go, as a standard
`cipher.AEAD`, without dependencies. Unlike AES-GCM it stays secure if a nonce is used
twice by accident.

> **Not audited.** Use it at your own risk.

It was written for [lneto](https://github.com/soypat/lneto), which needs it for
authenticated time (NTS, [RFC 8915](https://www.rfc-editor.org/rfc/rfc8915)).

```sh
go get github.com/MDr164/aes-siv-cmac
```

```go
aead, err := siv.NewAESSIVCMAC256(key) // 32 bytes, for example from the NTS key exchange
if err != nil {
	return err
}
sealed := aead.Seal(nil, nonce, plaintext, additionalData)
opened, err := aead.Open(nil, nonce, sealed, additionalData)
```

Without a nonce (nil or empty) the same input always gives the same output.

## Contributing

The [contributing guide](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md) applies to all Kyanite repositories.
Working with an LLM? [AGENTS.md](AGENTS.md) is written for it, and
[Using LLMs](https://github.com/kyanitecomputer/.github/blob/main/CONTRIBUTING.md#using-llms) has the
rules. Please report vulnerabilities [in private](https://github.com/kyanitecomputer/.github/blob/main/SECURITY.md).

## License

[MIT](LICENSE). Derived from the generic code of
[secure-io/siv-go](https://github.com/secure-io/siv-go), Copyright 2018 SecureIO.
