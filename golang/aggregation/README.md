# Falcon aggregation Go API

Import `github.com/siddkapo/lazer/golang/aggregation`. Requires Linux, cgo,
a C compiler, and the native archive built in the LaZer repository root.
The wrapper statically links `libaggfalcon.a` and runs in the calling process.

From the LaZer root:

```sh
make -j2 libaggfalcon.a
cd golang/aggregation
CGO_ENABLED=1 go test ./...
```

For a local Fabric checkout, add a Go module replacement pointing to the
absolute path of `lazer/golang/aggregation`. Build the native archive on the
target machine before building Fabric. The archive is a local build dependency.

```go
func Aggregate(mode Mode, endorsements []Endorsement) (AggregateSignature, error)
func Verify(mode Mode, inputs []PublicInput, aggregate AggregateSignature) error
```

Modes are `ModeNaive`, `ModePublicSalt`, and `ModeDefault`. `ModeAllSalts` is
reserved and returns `ErrUnsupported`. Default uses the native compiled threshold.
There is no setup operation.

`PublicInput` contains `PublicKey` and `Message` byte slices. `Endorsement`
contains a `PublicInput` and a `Signature` byte slice. Use raw unpadded
Falcon-512 keys, full signed messages, and actual signature lengths.
`AggregateSignature` is a Go-owned byte slice containing the complete serialized
result, including public salts. Preserve the endorsement order in Verify inputs.
Verify returns nil on success. Errors support `errors.Is` with the package's
exported sentinel errors. Keep input slices immutable for the duration of calls.
Native input copies and output buffers are freed internally.

The test fixture contains public keys, messages, and signatures generated with
Fabric's local liboqs Falcon-512 implementation. Private keys are omitted.
Tests exercise all supported modes, malformed proofs, altered messages,
invalid signatures, and mode errors. Run with `GOEXPERIMENT=cgocheck2` to enable
additional cgo pointer checks on Go versions supporting that option.
