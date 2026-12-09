# Valid-Sudoku
Valid Sudoku 
class Solution:
    def isValidSudoku(self, b):
        r = [set() for _ in range(9)]
        c = [set() for _ in range(9)]
        x = [set() for _ in range(9)]
        for i in range(9):
            for j in range(9):
                v = b[i][j]
                if v == '.':
                    continue
                k = (i // 3) * 3 + j // 3
                if v in r[i]:
                    return False
                if v in c[j]:
                    return False
                if v in x[k]:
                    return False
                r[i].add(v)
                c[j].add(v)
                x[k].add(v)
        return True