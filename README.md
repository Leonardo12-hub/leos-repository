# leos-repository

SET mark = 78
IF mark >= 50 THEN
    PRINT "Lulus"
ELSE
    PRINT "Gagal"
ENDIF

FOR count = 1 TO 3
    PRINT "Semak"
ENDFOR

tapak = float(input("Masukkan panjang tapak: "))
tinggi = float(input("Masukkan tinggi: "))

luas = 0.5 * tapak * tinggi
print("Luas segi tiga ialah:", luas)
