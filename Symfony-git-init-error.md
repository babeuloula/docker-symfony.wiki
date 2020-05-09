If you have this error:

![error](https://user-images.githubusercontent.com/4849233/81469819-7b47d700-91e7-11ea-87d2-83b151f2b82e.png)

Just run with argument `--no-git`: 

```bash
docker run --rm -it \
    --name my_symfony_app \
    --user ${UID}:${GID} \
    -v "$(pwd)":/usr/src/myapp \
    -w /usr/src/myapp \
    babeuloula/symfony:latest \
    symfony new --no-git my_project
```