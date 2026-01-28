# Longest-Palindromic-Substring
class Solution:  def longestPalindrome(self, s: str) -> str:   r=""   for i in range(len(s)):    for j in(i,i+1):     l=i     while l>=0 and j&lt;len(s) and s[l]==s[j]:l-=1;j+=1     t=s[l+1:j]     if len(t)>len(r):r=t   return r
