1. Install package <br>
`sudo pip install mecab-python3`
1. Test from python
```python
import MeCab

str = "となりの隣がとなりのトトロ"
tagger = MeCab.Tagger()
print(tagger.parse(str))
```

```bash
sai@ubuntu:~/Desktop/github/JapineseMaker/src$ python3 main.py 
となり	名詞,一般,*,*,*,*,となり,トナリ,トナリ
の	助詞,連体化,*,*,*,*,の,ノ,ノ
隣	名詞,一般,*,*,*,*,隣,トナリ,トナリ
が	助詞,格助詞,一般,*,*,*,が,ガ,ガ
となり	名詞,一般,*,*,*,*,となり,トナリ,トナリ
の	助詞,連体化,*,*,*,*,の,ノ,ノ
トトロ	名詞,一般,*,*,*,*,*
EOS
```