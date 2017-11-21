### Link to other parts of a page

Use anchor tags, then link to the anchor via a fragment identifier. See example:

```markdown
Here is some text. I'm going to link to one of the headers [below this paragraph](#next-paragraph)

## Header 1

## <a name="next-paragraph></a> The paragraph I want to link to
```

### Add a code block

#### API calls
    ```
    GET /receipts/v4/schemas
    ```

results in:

```
GET /receipts/v4/schemas
```

#### cURL calls (specify `bash` as the language for the block)
    ```bash
    curl -k -v -H "Accept: application/json" \
    -H "Authorization: Bearer <token>" \
    https://us.api.concursolutions.com/profile/v1/me
    ```

results in:

```bash
curl -k -v -H "Accept: application/json" \
-H "Authorization: Bearer <token>" \
https://us.api.concursolutions.com/profile/v1/me
```

#### Other code or markup (specify the language for the block)
    ```json
    {
        "hello": "world"
    }
    ```

results in:

```json
{
    "hello": "world"
}
```