tags: #python 

## How to regenerate docu?

  

(If the docu is already created just do step 3)

  

1. Use the automatic docu generation to fetch from module docstrings

  

~~~bash

sphinx-apidoc -o docs/source/ .

~~~

  

2. Create the html

  

~~~bash

cd docs

make html

~~~

  

3. Open the /docs/build/html/index.html by simply clicking on it

  

Useful link: https://ekbanaml.github.io/python/Using-Sphinx-To-Generate-Documentation-From-Python-Doc-String/