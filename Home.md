# LaSer wiki

Handling encodings
------------------
Most of the LaTeX and the Extracted Data files are text files or ```cp1252``` encoded files. The following snippet reads from an encoded file.
```
text = open('filename', 'r').read().decode('cp1252', errors='ignore')
```
The following writes an encoded string to a file.
```
import codecs

out = codecs.open('filename', 'w', 'cp1252')
out.write(u'unicode_string')
out.close()
```