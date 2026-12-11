# bbd
<br/>
class Solution:
    def canMakeSubsequence(self, s: str, t: str) -> bool:
        i = 0
        j = 0
        used = False

        while i < len(s) and j < len(t):
            if s[i] == t[j]:
                i += 1
                j += 1
            elif not used:
                used = True
                i += 1
                j += 1
            else:
                i += 1

        return j == len(t)
