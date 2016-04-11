#### Download the trained textblob pickle file

[Download textblob_api.pickle](https://github.com/prodicus/spamfilter/releases/download/v0.0.3/textblob_api.pickle) in release [v0.0.3](https://github.com/prodicus/spamfilter/releases/tag/v0.0.3)

#### Demo
```python
>>> import dill
>>> 
>>> # assuming that 'textblob_api.pickle' file is in the current directory
>>> f = open('textblob_api.pickle', 'rb')
>>> cl = dill.load(f)
>>>
>>> spam_text = \
...  "My Dear Friend, How are you and your family? I hope you all "\
...  "are fine. My dear I know that this mail will come to you as a"\
...  "surprise, but it's for my urgent need for a foreign partner that"\
...  "made me to contact you for your sincere genuine assistance My"\
...  "name is Mr.Herman Hirdiramani, I am a banker by profession "\
...  "currently holding the post of Director Auditing Department "\
...  "in the Islamic Development Bank(IsDB)here in Ouagadougou, "\
...  "Burkina Faso. I got your email information through the "\
...  "Burkina's Chamber of Commerce and industry on foreign business"\
...  "relations here in Ouagadougou Burkina Faso I haven'disclose "\
...  "this deal to any body I hope that you will not expose or betray"\
...  "this trust and confident that I am about to repose on you for"\
...  "the mutual benefit of our both families. I need your urgent"\
...  "assistance in transferring the sum of Eight Million,Four "\
...  "Hundred and Fifty Thousand United States Dollars ($8,450,000:00)"\
...  "into your account within 14 working banking days This money has "\
...  "been dormant for years in our bank without claim due to the owner"\
...  "of this fund died along with his entire family and his supposed"\
...  "next of kin in an underground train crash since years ago."\
...  "For your further informations please visit "\
...  "http://news.bbc.co.uk/2/hi/5141542.stm)"
>>>
>>> cl.classify(spam_text)
'spam'
>>>
```