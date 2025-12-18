# Font Check

## Overview
This Python module takes a font and renders test text in several different strings and languages. The results are combined into an image and saved to
disk for a user to compare the results. 

## Installation

To install this package, run the following command:

```bash
pip install font_check
```

### Usage

```python
from font_check.module import FontRendererKh
fontkh = FontRendererKh(font_path="khFont.ttf", columns=3)
fontkh.render_all()
```


## Contributing
Contributions to this module are welcome. Please feel free to fork the repository, make changes, and submit a pull request.

## License
This project is licensed under the MIT License - see the LICENSE file for details.


