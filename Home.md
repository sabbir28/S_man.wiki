# S_man

The Request Sender Tool is a Python command-line utility that enables users to send HTTP requests to a server with different data types. It supports various request methods, including GET and POST, and allows users to specify custom headers, URL parameters, and content types.

## Usage

To use the Request Sender Tool, follow these steps:

1. Clone the repository or download the `sman.py` file.
2. Open a terminal or command prompt.
3. Navigate to the directory where the `sman.py` file is located.
4. Run the tool using the following command:

   ```
   python sman.py -u <url> -r <request> [-d <data>] [-H <headers>] [-p <parameters>] [-t <content-type>]
   ```

   Replace the placeholders (`<url>`, `<request>`, `<data>`, `<headers>`, `<parameters>`, `<content-type>`) with the appropriate values.

5. View the response returned by the server.

### Arguments

The Request Sender Tool accepts the following arguments:

- `-u, --url`: Specifies the URL of the server to send the request to. (Required)
- `-r, --request`: Specifies the HTTP request method to use (`get` or `post`). (Required)
- `-d, --data`: Specifies the data to include in the request. (Optional)
- `-H, --headers`: Specifies custom headers to include in the request in JSON format. (Optional)
- `-p, --params`: Specifies URL parameters to include in the request in JSON format. (Optional)
- `-t, --content-type`: Specifies the content type of the request. Defaults to `application/json`. (Optional)

## Supported Data Types

The Request Sender Tool supports the following data types:

- JSON (JavaScript Object Notation): A lightweight data interchange format that is human-readable and machine-parseable.
- XML (eXtensible Markup Language): A format for representing structured data using tags and attributes.
- Form Data: Data sent using HTML forms with encoding types of `application/x-www-form-urlencoded` or `multipart/form-data`.
- Plain Text: Simple plain text data for basic data transmission.
- Binary Data: Binary files such as images, audio, or video files.
- GraphQL: A query language for APIs that allows structured requests and retrieval of specific data.
- Protobuf (Protocol Buffers): A binary serialization format for structured data with a specific schema.

## Examples

Here are a few examples to demonstrate how to use the Request Sender Tool:

### Send a POST request with JSON data

```
python sman.py -u https://example.com/api -r post -d '{"name": "John", "age": 30}'
```

### Send a GET request with custom headers and URL parameters

```
python sman.py -u https://example.com/api -r get -H '{"Authorization": "Bearer token"}' -p '{"page": 1, "limit": 10}'
```

### Send a POST request with form data

```
python sman.py -u https://example.com/submit -r post -d 'username=johndoe&password=secret' -t application/x-www-form-urlencoded
```

## Dependencies

The Request Sender Tool requires the following dependencies:

- Python 3.x
- requests
- argparse
- json
- colorama

You can install these dependencies using pip:

```
pip install requests argparse colorama
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more information.

---

The Request Sender Tool is a handy utility for testing APIs, interacting with web services, or performing data exchange with a server.

 It provides flexibility in sending requests with different data types, making it a versatile tool for developers and testers alike.