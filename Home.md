## Introduction

Blue was created to solve a few data processing challenges encountered in the Link Crew Program at Lewiston High School.  Frequently, lists of student names were obtained from forms and needed to be compared to a master list.  There were several steps in the process where one needed to find all names appearing on one list but not the other. Since the lists were frequently very large, the first problem that this program solves is that of taking diffs of files (not neccessarily line by line).

The second problem that this script solves is that of reducing the amount of information in each file. Often times the master list of students contained a lot of information about each student. For the program it was often that all that is needed is the homeroom and email of each student appearing on a list.  Thus in this program is a small implementation of the `cut` program, so that users can select the columns they need. 

## Why Not Just Use `cut`, `sed`, and `awk`?

The people this program was built to help are primarily teachers.  They are very busy, and these programs can have a steep learning curve to those who are not familiar to them, let alone not being familiar with any CLI tools. This program was created so that they don't have to spend their valuable time learning to use tools such as these (although I believe that learning these three programs is time well spent), and get right to analyzing the data that they have gathered from their students. 