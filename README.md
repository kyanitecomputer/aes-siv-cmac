# aes-siv-cmac

Package `siv` implements AES-SIV-CMAC authenticated encryption as specified in
[RFC 5297](https://www.rfc-editor.org/rfc/rfc5297), exposing the standard
`cipher.AEAD` interface.

AES-SIV is a nonce-misuse-resistant AEAD: unlike AES-GCM it remains secure even
when a nonce is accidentally reused, because the synthetic IV is derived
deterministically from the ciphertext.

The implementation is derived from the generic (non-asm) code in
[github.com/secure-io/siv-go](https://github.com/secure-io/siv-go) (MIT licence,
Copyright 2018 SecureIO) without any external dependencies.

## Usage

```go
aead, err := siv.NewAESSIVCMAC256(key) // key must be 32 bytes
if err != nil {
	// handle error
}

ciphertext := aead.Seal(nil, nonce, plaintext, additionalData)
plaintext, err := aead.Open(nil, nonce, ciphertext, additionalData)
```

A nil or empty nonce is accepted for deterministic (nonce-less) operation.

## Testing

```sh
go test ./...
```

## DISCLAIMER

This package has been made for usage in lneto for
[RFC 8915](https://www.rfc-editor.org/rfc/rfc8915) (Network Time Security) as it
mandates `AEAD_AES_SIV_CMAC_256` for authenticated NTP packets. One can use
`NewAESSIVCMAC256` with the 32-byte keys exported by the NTS-KE TLS exchange.
This package has NOT been audited and usage happens at your own risk.

## License

[MIT](LICENSE)
