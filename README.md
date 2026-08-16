# Usage

Build from Git URL into a temporary image and run immediately

```
docker run -p 3000:3000 $(docker build -q https://github.com/dev-ansung/rails-app.git)
```