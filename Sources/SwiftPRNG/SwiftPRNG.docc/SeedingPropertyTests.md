# Seeding property tests

Run swift-property-based's `propertyCheck` on a seed, so a failure reproduces from one number.

## Overview

swift-property-based seeds each run from its own generator, and its generators draw through the
standard library's `random(in:using:)`. A failure it reports can change from one Swift release
to the next, or from one version of the package to the next. To make a property test
reproducible everywhere, give `propertyCheck` a seed as its only input, and make every draw in
the body from a generator seeded with it:

```swift
let seeds = Generator<UInt64, Shrink.None<UInt64>> { $0.next() }
await propertyCheck(input: seeds) { seed in
    var generator = Xoshiro256StarStar(seed: seed)
    let lanes = ["north", "south", "east", "west"]
    let packets = generator.integer(in: 1 ... 20)
    var delivered: [String] = []
    for _ in 0 ..< packets {
        if generator.bernoulli(0.1) { continue }  // dropped
        delivered.append(generator.element(in: lanes)!)  // lanes isn't empty
    }

    #expect(delivered.count <= packets)
    #expect(delivered.allSatisfy { lanes.contains($0) })
}
```

When a check fails, `propertyCheck` reports the input, `Failure occured with input 9351207.`
To replay that case, run the same body with `Gen.always` in place of `seeds`:

```swift
await propertyCheck(count: 1, input: Gen<UInt64>.always(9_351_207)) { seed in
    var generator = Xoshiro256StarStar(seed: seed)
    // The same body as above.
}
```

The draws (``/Sampling``'s `integer(in:)`, `bernoulli(_:)` and `element(in:)`) give the same
answers for that seed on every platform and in every release, so the seed can go in a bug report
or stay in the suite as a regression test.

Shrinking is lost. The seed is the input, and a smaller seed gives an unrelated case, so
`propertyCheck` reports the failing seed as it found it.

The failure message also suggests adding a `.fixedSeed(…)` trait. That string is
swift-property-based's own generator state and can change between its releases, so keep the
seed it reports as the input instead.
