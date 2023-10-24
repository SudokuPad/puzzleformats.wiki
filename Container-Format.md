## Concept
This format should serve as an annotated container for multiple formats for the same dataset or puzzle. Ideally it should support some general metadata such as author and title, and annotate formats, versioning and encoding for contained data. It should also support some general, beneficial encodings, such as compression and base64 encoding. Additionally, for the sake of efficiency, it should be capable to strip basic encoding and compression from the contained data streams to avoid expensive double encodings.

Another consideration might be a plain-text, unencoded header that contains encoding information for the entire package. This header might be plain-text or a compact binary format.

## Notes
Encoding information for the container itself inside the container is useless as to parse it, the encoding must already be understood.

## Sample
```
{
	format: 'puzcontainer',
	version: '0.1',
	data: [
		{format: 'penpa', version: '1.x', encoding: 'b64lz', data: '...'},
		{format: 'scl', version: '1.0', encoding: 'b64pzip', data: '...'},
	]
}
```