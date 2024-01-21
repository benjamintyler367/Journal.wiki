In this lab we learned more basic scripting. We used 3 scripts in this lab.

The first script we made asked us for our name and then said "nice to meet you _name_" 

``
_#_!/bin/bash
_#_ A simple script

echo -e "please enter your name: "
read name
echo "Nice to meet you $name"
``

The second script gives you the weather through the terminal. The code for it is almost 200 lines long so here is the link to it instead of taking up 200 lines in this GitHub post. [Link ](https://raw.githubusercontent.com/alexanderepstein/Bash-Snippets/master/weather/weather)

The third one we did was a python script that translated English to pig Latin through the terminal. Here is the code of it:

``
_#_ latin_translator.py 

_#_ request user for input
user_input = input("Input text to translate to pig latin: ")
print("User Text: ", user_input)

_#_ This step breaks the words into a list
updated_user_input = user_input.split(' ')

for j in updated_user_input:
 if len(j) >= 3: #only translate words with more than 3 characters
  j = j + "%say" % (j[0]) 
  j = j[1:]
  print(j)
 else:
  pass
``

The importance of this is to give us the basic knowledge of scripting. The reason why this is important is because scripting can automate entire sections of your job in the future as long as you are good at it. Connecting this to my personal life, one of my friends brothers JT does data basing for Hospitals. He has a majority of his week completely automated through python scripting. He told me the last time I saw him "40 out of the 60 hours I am clocked in every week is done by python scripting." If there is something that I can learn that will automate sections of my job so I can make money by just pressing run on a script I will learn it.








