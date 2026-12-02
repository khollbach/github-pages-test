# Snappy Compression

## Snappy

Snappy is a compression algorithm. You give it data, and it gives you back data, hopefully smaller, which is an alternate representation of the input data.

<details><summary>example</summary>

```text
~/code/tmp/zip$ ls -l
total 152K
-rw-r--r-- 1 kevan 149K May 30 13:28 story.txt

~/code/tmp/zip$ head story.txt




                ALICE'S ADVENTURES IN WONDERLAND

                          Lewis Carroll

               THE MILLENNIUM FULCRUM EDITION 2.9


~/code/tmp/zip$ hexyl story.txt | head -n6
┌────────┬─────────────────────────┬─────────────────────────┬────────┬────────┐
│00000000│ 0d 0a 0d 0a 0d 0a 0d 0a ┊ 20 20 20 20 20 20 20 20 │________┊        │
│00000010│ 20 20 20 20 20 20 20 20 ┊ 41 4c 49 43 45 27 53 20 │        ┊ALICE'S │
│00000020│ 41 44 56 45 4e 54 55 52 ┊ 45 53 20 49 4e 20 57 4f │ADVENTUR┊ES IN WO│
│00000030│ 4e 44 45 52 4c 41 4e 44 ┊ 0d 0a 0d 0a 20 20 20 20 │NDERLAND┊____    │
│00000040│ 20 20 20 20 20 20 20 20 ┊ 20 20 20 20 20 20 20 20 │        ┊        │

~/code/tmp/zip$ szip story.txt  # (compression happens...)

~/code/tmp/zip$ ls -l
total 88K
-rw-rw-r-- 1 kevan 87K May 30 13:28 story.txt.sz

~/code/tmp/zip$ hexyl story.txt.sz | head -n6
┌────────┬─────────────────────────┬─────────────────────────┬────────┬────────┐
│00000000│ ff 06 00 00 73 4e 61 50 ┊ 70 59 00 06 96 00 1b 2d │×•⋄⋄sNaP┊pY⋄•×⋄•-│
│00000010│ 7a 8c 80 80 04 04 0d 0a ┊ 09 02 00 20 3a 01 00 7c │z×××••__┊_•⋄ :•⋄|│
│00000020│ 41 4c 49 43 45 27 53 20 ┊ 41 44 56 45 4e 54 55 52 │ALICE'S ┊ADVENTUR│
│00000030│ 45 53 20 49 4e 20 57 4f ┊ 4e 44 45 52 4c 41 4e 44 │ES IN WO┊NDERLAND│
│00000040│ 01 36 3a 33 00 1d 01 30 ┊ 4c 65 77 69 73 20 43 61 │•6:3⋄••0┊Lewis Ca│
```
</details>

And it comes with the promise that you can retrieve the original input data.

<details open><summary>example</summary>

```text
~/code/tmp/zip$ ls -l
total 88K
-rw-rw-r-- 1 kevan 87K May 30 13:28 story.txt.sz

~/code/tmp/zip$ szip -d story.txt.sz  # (decompression happens...)

~/code/tmp/zip$ ls -l
total 152K
-rw-rw-r-- 1 kevan 149K May 30 13:28 story.txt
```
</details>

In code, that might look something like this:

```rust
fn main() -> Result<()> {
    let bytes = std::fs::read("story.txt")?;
    println!("{}", bytes.len()); // 152089

    let compressed_bytes = snappy::compress(&bytes);
    println!("{}", compressed_bytes.len()); // 88074

    let decompressed_bytes = snappy::decompress(&compressed_bytes)?;
    println!("{}", decompressed_bytes.len()); // 152089
    assert_eq!(bytes, decompressed_bytes);

    Ok(())
}
```

`compress` and `decompress` both take bytes as input, and produce bytes as output:

```rust
fn compress(bytes: &[u8]) -> Vec<u8> {
    // ...
}

fn decompress(bytes: &[u8]) -> Result<Vec<u8>> {
    // ...
}
```

`compress` always succeeds, but `decompress` can fail -- e.g., if you try to decompress something that was never compressed in the first place:

```rust
fn main() -> Result<()> {
    let bytes = std::fs::read("story.txt")?;
    snappy::decompress(&bytes)?; // fails here
    Ok(())
}
```

```text
Error: snappy: corrupt input (expected stream header but got unexpected chunk type byte 13)
```

## Why Snappy?

I decided to learn about Snappy because it's designed to be simple, but it's still a "real world" compression algorithm. I found out about it from a [tutorial](https://doc.rust-lang.org/nomicon/ffi.html#calling-foreign-functions) on how to call C code from Rust.

It's is also designed to be fast: it shouldn't take too long to compress (or decompress) something. But it's not guaranteed to find the smallest way of representing your input data.

In the example above, Snappy compresses 152089 input bytes into 88074 output bytes: ~60% of the original file size. Not bad! Other compression algorithms do better, but take longer:

||snappy|gzip|zstd|
|---|---|---|---|
|input file size|152089|152089|152089|
|output file size|88074|54433|56974|
|ratio|57.9%|35.8%|37.5%|
|compress time|~5ms|~20ms|~8ms|
|decompress time|~5ms|~5ms|~5ms|

## How does it work?

Compression works as follows.

As you're reading the input data, you write it exactly as-is to the output data. *Unless* there's repetition in the input. If you see a string you've already seen before, instead of spelling it out a second time, you write a message that says "I've seen this string before. I saw it 50 bytes ago. It was 15 bytes long.", encoded as `(copy, 50, 15)`.

For example, the text:

```text
There's a long repeated phrase in this sentence containing a long repeated phrase.
Here's the same sentence again:
There's a long repeated phrase in this sentence containing a long repeated phrase.
```

might compress as:

```text
(literal, "There's a long repeated phrase in this sentence containing")
(copy, 51, 23)
(literal, ". H")
(copy, 82, 6)
(literal, "the same")
(copy, 60, 10)
(literal, "again: ")
(copy, 115, 82)
```

Depending how exactly you represent the literal-vs-copy tag, and the offset and length numbers, this might only take half as many bytes as the uncompressed version.

The exact details of the bits and the bytes are [here](https://github.com/google/snappy/blob/main/format_description.txt).

## Decompression

When you're decompressing, the input is a sequence of 'literal' and 'copy' tags, described above, and the output will be the original data.

So to decompress, you loop over the tags in the compressed representation, and for each:
* literal => append that literal data to the output
* copy => copy-paste from some earlier position in the output (according to the given offset and length), and append *that* to the output

<details><summary>code</summary>

```rust
use std::io::Read;

use anyhow::{Context, Result, ensure};

pub fn decompress(mut input: &[u8]) -> Result<Vec<u8>> {
    let total_len: u32 = read_varint(&mut input)?;
    let total_len = usize::try_from(total_len).unwrap();
    let mut out = Vec::with_capacity(total_len);

    while out.len() < total_len {
        match read_tag(&mut input)? {
            Tag::Literal { len } => decompress_literal(&mut input, len, &mut out)?,
            Tag::Copy { offset, len } => decompress_copy(offset, len, &mut out)?,
        }
    }
    ensure!(out.len() == total_len);

    Ok(out)
}

fn decompress_literal<R: Read>(r: &mut R, len: u32, out: &mut Vec<u8>) -> Result<()> {
    let len = usize::try_from(len).unwrap();
    ensure!(out.len() + len <= out.capacity());

    let len = u64::try_from(len).unwrap();
    r.take(len).read_to_end(out)?;

    Ok(())
}

fn decompress_copy(offset: u32, len: u8, out: &mut Vec<u8>) -> Result<()> {
    let offset = usize::try_from(offset).unwrap();
    let len = usize::from(len);

    ensure!(offset != 0);
    ensure!(offset <= out.len());
    let start = out.len() - offset;

    ensure!(out.len() + len <= out.capacity());
    for i in 0..len {
        out.push(out[start + i]);
    }

    Ok(())
}

fn read_varint<R: Read>(r: &mut R) -> Result<u32> {
    let mut out = 0;

    for i in 0.. {
        let mut buf = [0];
        r.read_exact(&mut buf)?;
        let byte = buf[0];

        ensure!(i < 4 || byte & 0xf0 == 0);

        let low_bits = u32::from(byte & 0x7f);
        let high_bit = byte & 0x80 != 0;

        out |= low_bits << (7 * i);
        if !high_bit {
            break;
        }
    }

    Ok(out)
}

enum Tag {
    Literal { len: u32 },
    Copy { offset: u32, len: u8 },
}

fn read_tag<R: Read>(r: &mut R) -> Result<Tag> {
    let mut buf = [0];
    r.read_exact(&mut buf)?;
    let tag_byte = buf[0];

    match parse_tag_byte(tag_byte) {
        TagByte::LiteralLengthValue(len) => Ok(Tag::Literal { len: len.into() }),
        TagByte::LiteralLengthNumBytes(n) => {
            let mut buf = [0; 4];
            r.read_exact(&mut buf[..n.into()])?;

            let len = u32::from_le_bytes(buf).checked_add(1).context("overflow")?;
            Ok(Tag::Literal { len })
        }
        TagByte::Copy {
            len,
            offset_high_bits,
            offset_num_bytes,
        } => {
            let mut buf = [0; 4];
            r.read_exact(&mut buf[..offset_num_bytes.into()])?;

            let mut offset = u32::from_le_bytes(buf);
            offset |= offset_high_bits;

            Ok(Tag::Copy { offset, len })
        }
    }
}

enum TagByte {
    LiteralLengthValue(u8),
    LiteralLengthNumBytes(u8),
    Copy {
        len: u8,
        offset_high_bits: u32,
        offset_num_bytes: u8,
    },
}

fn parse_tag_byte(tag_byte: u8) -> TagByte {
    match tag_byte & 0x3 {
        0 => match tag_byte >> 2 {
            60 => TagByte::LiteralLengthNumBytes(1),
            61 => TagByte::LiteralLengthNumBytes(2),
            62 => TagByte::LiteralLengthNumBytes(3),
            63 => TagByte::LiteralLengthNumBytes(4),
            n => TagByte::LiteralLengthValue(n + 1),
        },
        1 => TagByte::Copy {
            // middle 3 bits
            len: ((tag_byte >> 2) & 0x7) + 4,
            // high 3 bits
            offset_high_bits: u32::from(tag_byte >> 5) << 8,
            offset_num_bytes: 1,
        },
        2 => TagByte::Copy {
            len: (tag_byte >> 2) + 1,
            offset_high_bits: 0,
            offset_num_bytes: 2,
        },
        3 => TagByte::Copy {
            len: (tag_byte >> 2) + 1,
            offset_high_bits: 0,
            offset_num_bytes: 4,
        },
        _ => unreachable!(),
    }
}
```
</details>

## Compression

When you're decompressing, you don't have a ton of choices to make. You need to retrieve the original uncompressed data, and the file format is basically a sequence of instructions on how to get there: "append this string", "copy-paste this section", and so on. So you follow these instructions in a loop until you're done.

Compression is a little more open-ended. There's more than one way to represent the input data as a sequence of literals and copies. And there's a tradeoff between runtime and compression ratio. If you spend more time looking for patterns in the input, you might be able to squeeze it into fewer bytes.

E.g., suppose the input is 2 million bytes long, and we've already compressed the first half of it. The second half starts with "This is an interesting sentence" -- call this string `S`. The naive approach is to look through all 1 million bytes to find the longest prefix of `S`. E.g., we might find "This is an", which would let us compress the first 10 bytes of `S` as a 'copy' tag, which only takes a few bytes. The main problem with this approach is that we're re-scanning much of the input, possibly many times -- I'm guessing we'd end up with two nested for loops, and at least O(n^2) runtime.

This is what Snappy does:
* Keep track of 4-byte patterns we've seen so far (e.g. "This", "his ", "is a", "s an", " an ", "an i", ...) and remember their position in the input data.
* If we see a pattern we've already seen before, emit a 'copy' tag pointing to its most recent occurrence. Make the "length" field of this copy tag as large as possible while still being correct.

It uses a hash table to store known patterns, and runs in O(n) time on an input of length n.

<details><summary>code</summary>

```rust
use std::cmp::min;

const BLOCK_SIZE: usize = 64 * 1024;
const MAX_COPY_LEN: usize = 64;

/// Panics if input.len() > u32::MAX.
pub fn compress(input: &[u8]) -> Vec<u8> {
    let n = u32::try_from(input.len()).expect("input len must fit in a u32");

    let mut out = Vec::with_capacity(out_buf_capacity(n));

    // Header: uncompressed length.
    write_varint(n, &mut out);

    for chunk in input.chunks(BLOCK_SIZE) {
        compress_block(chunk, &mut out);
    }

    out
}

fn compress_block(input: &[u8], out: &mut Vec<u8>) {
    let n = input.len();

    let mut seen = HashTable::new();
    let mut emitted = 0; // num input bytes compressed so far

    let mut i = 0;
    let i_limit = n.saturating_sub(3); // exclusive
    while i < i_limit {
        let mut next_i = i + 1;

        // Have we seen this 4-byte pattern before?
        let i0 = seen.get(&input[i..i + 4]);
        if i != 0 && input[i..i + 4] == input[i0..i0 + 4] {
            // It's a match!
            let offset = i - i0;
            let len = match_len(input, i, i0);

            if emitted < i {
                emit_literal(&input[emitted..i], out);
                emitted = i;
            }

            emit_copy(offset, len, out);
            emitted += len;

            next_i = min(i + len, i_limit);
        }

        while i < next_i {
            seen.insert(&input[i..i + 4], i);
            i += 1;
        }
    }

    if emitted < n {
        emit_literal(&input[emitted..n], out);
    }
}

/// Extend the match as much as possible:
/// find the first place where the slices differ.
fn match_len(input: &[u8], i: usize, i0: usize) -> usize {
    assert!(i0 < i);
    assert_eq!(input[i..i + 4], input[i0..i0 + 4]);

    let mut match_len = 4;
    while match_len < MAX_COPY_LEN
        && i + match_len < input.len()
        && input[i + match_len] == input[i0 + match_len]
    {
        match_len += 1;
    }
    match_len
}

fn emit_literal(data: &[u8], out: &mut Vec<u8>) {
    emit_literal_tag(data.len(), out);
    out.extend_from_slice(data);
}

fn emit_literal_tag(len: usize, out: &mut Vec<u8>) {
    assert!(len != 0);
    assert!(len <= usize::try_from(u32::MAX).unwrap());

    if len <= 60 {
        let len = u8::try_from(len).unwrap();
        let tag_byte = (len - 1) << 2;
        out.push(tag_byte);
    } else {
        let len = u32::try_from(len).unwrap();
        let len_minus_one = len - 1;

        let num_empty_bytes: u32 = len_minus_one.leading_zeros() / 8;
        let num_bytes = 4 - u8::try_from(num_empty_bytes).unwrap();

        let tag_byte = (59 + num_bytes) << 2;
        out.push(tag_byte);

        let buf = len_minus_one.to_le_bytes();
        out.extend_from_slice(&buf[..num_bytes.into()]);
    }
}

fn emit_copy(offset: usize, len: usize, out: &mut Vec<u8>) {
    assert!(offset != 0);
    assert!(offset <= usize::try_from(u32::MAX).unwrap());
    assert!(len != 0);
    assert!(len <= MAX_COPY_LEN);

    // "1-byte" offset
    if (4..=11).contains(&len) && offset < (1 << 11) {
        let len_minus_4 = u8::try_from(len - 4).unwrap();
        assert!(len_minus_4 <= 0x7);

        let offset_high_bits = u8::try_from(offset >> 8).unwrap();
        assert!(offset_high_bits <= 0x7);
        let offset_low_byte = u8::try_from(offset & 0xff).unwrap();

        let tag_byte = offset_high_bits << 5 | len_minus_4 << 2 | 0x1;
        out.push(tag_byte);
        out.push(offset_low_byte);
    }
    // 2-byte offset
    else if let Ok(offset) = u16::try_from(offset) {
        let tag_byte = u8::try_from(len - 1).unwrap() << 2 | 0x2;
        out.push(tag_byte);
        out.extend_from_slice(&offset.to_le_bytes());
    }
    // 4-byte offset
    else {
        let offset = u32::try_from(offset).unwrap();
        let tag_byte = u8::try_from(len - 1).unwrap() << 2 | 0x3;
        out.push(tag_byte);
        out.extend_from_slice(&offset.to_le_bytes());
    }
}

fn write_varint(mut x: u32, out: &mut Vec<u8>) {
    loop {
        let low_bits = x & 0x7f;
        let high_bit = if x == low_bits { 0 } else { 0x80 };
        out.push(high_bit | u8::try_from(low_bits).unwrap());

        x >>= 7;
        if x == 0 {
            break;
        }
    }
}

const NUM_BUCKETS: usize = 16 * 1024;

struct HashTable {
    buckets: Vec<usize>,
}

impl HashTable {
    fn new() -> Self {
        Self {
            buckets: vec![0; NUM_BUCKETS],
        }
    }

    /// There may be collisions! This will return a valid index, which *might*
    /// be a match. It's up to you to check whether the bytes at that index are
    /// actually a match.
    fn get(&self, pattern: &[u8]) -> usize {
        self.buckets[hash(pattern)]
    }

    fn insert(&mut self, pattern: &[u8], index: usize) {
        self.buckets[hash(pattern)] = index;
    }
}

fn hash(pattern: &[u8]) -> usize {
    assert_eq!(pattern.len(), 4);
    let pattern = u32::from_le_bytes(pattern.try_into().unwrap());

    let hash: u32 = pattern.wrapping_mul(0x1e35_a7bd);
    usize::try_from(hash).unwrap() % NUM_BUCKETS
}

/// How much space to pre-allocate in the output buffer.
fn out_buf_capacity(uncompressed_len: u32) -> usize {
    max_compressed_len(uncompressed_len)
        .try_into()
        .unwrap_or(isize::MAX)
        .try_into()
        .unwrap()
}

fn max_compressed_len(uncompressed_len: u32) -> u64 {
    let n = u64::from(uncompressed_len);
    5 + n + n / 64
}
```
</details>

There are other approaches to detecting repetition in the input data. The catch-all term for these types of compression algorithms is "LZ77".

<details><summary>Bonus: run-length encoding</summary>

<br>

One thing you might want to do is efficiently compress a long string containing a single repeated byte:

```text
AAAAAAAAAA
```

Using literal and copy tags, you might represent this as:

```text
(literal, "AAAAA")
(copy, 5, 5)
```

But it would be nice if there was a way to write something like:

```text
(repeat, 'A', 10)
```

This idea is called "run-length encoding".

It turns out you get this for free if you allow "overlapping" copies:

```text
(literal, "A")
(copy, 1, 9)
```

The 'copy' tag means "go back 1 byte, and copy 9 bytes". But what does it mean to copy 9 bytes when there's only 1 byte in the output buffer?

```text
before decompressing anything
buffer: __________

after decompressing (literal "A")
buffer: A_________

while decompressing (copy, 1, 9)
buffer: A_________
        ^^^^^^^^^  <- this
         ^^^^^^^^^ <- that
```

How should we copy `this` to `that` when the ranges overlap?

Let's copy one byte at a time:
* read the next byte of `this`
* write the next byte of `that`
* ... repeat until done

What ends up happening is we read bytes that we've just written, and the final output is:

```text
after decompressing (copy, 1, 9)
buffer: AAAAAAAAAA
         ^^^^^^^^^ <- that
```

Neat!
</details>
