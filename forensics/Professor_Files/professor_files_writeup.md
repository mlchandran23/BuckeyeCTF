# Challenge: The Professor's Files
**CTF**: BuckeyeCTF 2025  
**Category**: Web  
**Difficulty**: Beginner  
**Date Solved**: Nov 7, 2025

## Challenge Description
This is a good forensics challenge to start with.

A professor uploaded their ethics report for review, but something about it seems… off. The document’s formatting feels inconsistent, almost like it was edited by hand rather than exported normally. The metadata looks strange too, and there’s a rumor that the professor hides sensitive data in plain sight

## Solve

In order to see the forensics of the docx file, you will need to extract it. You can plug in the file path into script.py, and it will use the zipfile module to extract the docx properties. Once you have the extracted directory, you can run:
" grep -r "bctf{" " 
to recursively search the directory to find the flag.
