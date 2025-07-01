# volta for NodeJS

Install volta on your machine: [https://docs.volta.sh/guide/getting-started](https://docs.volta.sh/guide/getting-started)

For windows, ensure to delete the node JS path from system variables: `C:\Program Files\nodejs\`, volta will automatically include `C:\Program Files\Volta\` during the installation.

### Get all required nodejs version
Install required nodejs or npm packages using volta 
`volta install node@12.22.12 npm@6.14.16`

### Per project folder setup
* Go to the project directory ensure the configs are added by pinning it. This updates the package.json file.
`volta pin node@12.22.12 npm@6.14.16`
* now simply npm commands as usual. Since volta is in system path, it interprets any nodejs command and route it through itself, because of this, pinned version in the folder takes the effect.

### Install system-wide (latest) nodjs npm package
`volta install global node`

### Check volta installed nodejs packs
`volta list` 


# uv for python VM
Install UV : https://docs.astral.sh/uv/#installation

### Per project folder setup
`uv init` --> this creates 2 files as follows
* `pyproject.toml`, update dependencies version by copy pasting deps from requirements.txt (ofcourse in json friendly format)
* `.python-version` just mention the python version needed like 3.12 or 3.13

`uv run` will do wonders! or whatever suits your need. uv creates venv for you and runs the app

`uv run waitress-serve --list=0.0.0.0:5000 server:app` 


