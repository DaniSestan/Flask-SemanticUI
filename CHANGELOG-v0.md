# Changelog

## Note any significant changes in the dev - or any other branch - in this section, prior to a PR is merged to 'main' branch.

#### checkout main branch
#### start venv
python3 -m venv .venv
source .venv/bin/activate

#### modify files:

#### `setup.py` file
```
REQUIREMENTS = ["Flask>=3.1.2"]
```

#### `requirements/dev.txt` file
```
flask==3.1.2
# [...]
cython<3.0.0
# [...]
wheel==0.46.1
# [...]
flask-wtf==1.2.2
```

#### install pkg requirements
pip install -e .

#### Run the app
`python3 -m flask --app sample_app.semantic.app run --port 5000 --debug`

## [Unreleased](https://github.com/DaniSestan/Flask-SemanticUI/tree/HEAD)

**Merged Pull Requests**

- Dev ([#1](https://github.com/DaniSestan/Flask-SemanticUI/pull/1)) by [DaniSestan](https://github.com/DaniSestan)

---
*This changelog was generated using [github-changelog-md](http://changelog.seapagan.net/) by [Seapagan](https://github.com/seapagan)*

