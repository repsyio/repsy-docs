+++
title = "Publishing a PyPI Package"
weight = 620
description = "Build a Python package with setuptools and wheel, then upload its distribution archives to a registry with twine."
+++

Let's create a basic Python package to upload. Before proceeding, please make sure that you have the latest versions of necessary tools used to build and upload Python packages.

````bash
python -m pip install setuptools wheel twine
````

The `setuptools` is used to build Python packages and to create distribution archives. You will also need a package wheel to be able to create wheel archives. The `twine` is a utility tool
that is used to upload packages to Python package index (PyPI), which is required to upload distribution archives to Repsy repository.

{{< steps >}}
### Create a Python project

Let's create a simple Python project called 'example-package'. First, open up your terminal/command prompt and create a base directory to hold your project files by typing the following command:

````bash
mkdir example_project && cd example_project
````

Then create project files and directories as follows:

````bash
mkdir example_package && touch example_package/__init__.py
````

Lastly, open `example_package/__init__.py` and add following lines in it:

````python
def print_hello_world():
    print('Hello World!')
````

Save and close the file.

Your project is now ready to build!

### Create distribution archives

In order to build the project and create distribution archives, you need to add one more file called `setup.py` to the root directory of your project. This file will contain information about the distribution. Please run:

```bash
touch setup.py
```

from the command line. Then add the following lines in the file:

```python
import setuptools

setuptools.setup(
  name="example_package",
  version="1.0.0",
  description="An example package.",
  packages=setuptools.find_packages()
)
```

The `setuptools` creates archive files with given information. All you need to do is to run `setup.py`. 

In the root directory of project, please run:

```bash
python setup.py sdist bdist_wheel
```

from the command line. 

The `sdist` command tells `setuptools` to create a source distribution which is basically a tarball of the source code. The `bdist_wheel` command creates a wheel. 

When the command is executed successfully, you will see two distribution archives created in the `dist/` directory. Now all you have to do is to upload them to your registry.

### Upload distribution archives

No matter if your repository is public or private, you must authenticate in order to upload packages. There are several ways to authenticate.

Here is the common one: the `.pypirc` files. These files allow you to define configuration for your registries. If you have not had it yet, create this file on the home directory by typing the following command in the command line.

```bash
touch $HOME/.pypirc
```

Then copy the following content into this file. {{< product "cloud" >}}Please do not forget to change the `<username>`, `<repo-name>`, and `<password>` placeholders with your exact Repsy credentials and registry name.{{< /product >}}{{< product "os" >}}Please do not forget to change the `<username>`, `<repo-name>`, and `<password>` placeholders with your username, the name of your repository and your password. `https://<your-repsy-host>` stands for the address of the package protocol port of your Repsy Open Source instance, see [Ports and Repository URLs](../../getting-started/ports-and-repository-urls/). Instead of the password you can use a [deploy token](../../getting-started/creating-a-deploy-token/) with the Read/Write access type: the username can be any value.{{< /product >}}

```text
[distutils]
index-servers =
    repsy

[repsy]
repository={{% repo-url %}}/<repo-name>
username=<username>
password=<password>
```

Since we do not recommend storing your password in the `.pypirc` file as a plain text, you can alternatively use `keyring` library.

After you authenticate, it's easy to upload packages; just run:

```bash
cd dist && python -m twine upload -r repsy *
```

from the command line.

Note that the `-r` argument is the name of the registry from the configuration file. 

That's all! {{< product "cloud" >}}You can now check out your new package on the Repsy panel.{{< /product >}}{{< product "os" >}}You can now check out your new package in the web UI of your instance. For a complete walk-through with `pyproject.toml`, `python -m build` and the rules Repsy applies to an upload, see [Publishing a Python Package with twine](../publishing-a-python-package-with-twine/).{{< /product >}}
{{< /steps >}}

### Publishing an SBOM

The SBOMs a wheel carries in `.dist-info/sboms/` ([PEP 770](https://peps.python.org/pep-0770/)) are kept as the version's
Software Bill of Materials. See [Publishing Your Own SBOM](../../getting-started/software-bill-of-materials/#pypi).
