A suggestions to deploy ScribusGenerator (command line interface) with a Dockerfile:  (by  [@4n70w4](https://github.com/berteh/ScribusGenerator/issues/140#issuecomment-503141229))

Dockerfile:
```
FROM python:2.7.16
COPY . /usr/src/myapp
WORKDIR /usr/src/myapp
```

Build:
```
docker build -t scribus-generator:0.1 .
```

Example:
```
docker run -it --rm -v ./docs:/usr/src/myapp/docs -w /usr/src/myapp scribus-generator:0.1 python ScribusGeneratorCLI.py docs/tpl.sla -c docs/data.csv -n file_%VAR_id%
```