# PyPI
Portable Wisdom is available on PyPI as package [`portable-wisdom`](https://pypi.org/project/portable-wisdom/).

1. Update the version key in `setup.py`.
2. Commit the change using the message format: "x.y.z → x.y.z".
3. Tag the commit using the format: "vx.y.z".
4. Push the commit and tag: `$ git push && git push --tags`. 
5. Create the build: `$ python3 -m build`.
6. Upload the build to PyPI: `$ python3 -m twine upload dist/portable_wisdom-x.y.z`.
7. Create a new release on GitHub.
   - The release title should be "vx.y.z".
   - For description, list the changes.
   - Upload the version's build files.


# Docker Hub
Portable Wisdom is available on Docker Hub as [`jacobbudin/portable-wisdom`](https://hub.docker.com/repository/docker/jacobbudin/portable-wisdom/general).
```
$ docker build -t portable-wisdom .
$ docker push jacobbudin/portable-wisdom
```