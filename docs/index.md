# Project Title (Replace Me)

> Short tagline goes here. Use this repo as your **canonical theme** for future docs.  
> Replace the project title and repo link in `mkdocs.yml`.

[View on GitHub](https://github.com/your-username/mkdocs-hacker-chic){ .hc-button }

---

## Quick Start

```bash
# install deps
pip install -r requirements.txt

# serve locally
mkdocs serve

# build
mkdocs build
```

## Admonitions / Callouts

!!! note "Heads up"
    This is a **note** using Material admonitions, restyled by `hacker.css`.

!!! tip "Pro tip"
    Keep docs minimal, task-oriented, and example-heavy.

!!! warning "Caution"
    Don’t commit secrets. Use placeholders in examples.

## Code with annotations

```python
def greet(name):        # (1)!
    return f"hi {name}" # (2)!

print(greet("world"))
```

1. Function definition.  
2. Returns a friendly string.

## Tabs

=== "curl"
    ```bash
    curl -H "Authorization: Bearer <token>" https://api.example.com/v1/things
    ```
=== "Python"
    ```python
    import requests
    requests.get("https://api.example.com/v1/things",
                 headers={"Authorization": "Bearer <token>"})
    ```

## Keyboard, Badges, and Inline

Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to open search.  
<span class="hc-badge">ALPHA</span> <span class="hc-badge hc-badge--pink">THEME</span>

---

### Footer notes

- Replace `repo_url` in `mkdocs.yml` so the header/footer GH link points to your repo.
- The top bar is a darker variant of your purple palette; sidebar/nav uses the primary hue.
