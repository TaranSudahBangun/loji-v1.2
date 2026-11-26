README
aduh bikin readme, ya intinya gini
nih kodingan masih cacat banget. ini yang buat juga ga niat somehow.

ini optimasinya buat (isthatyouloji)

try:
        # Kirim system prompt + maksimal 8 chat terakhir biar memori nggak bengkak
        konteks_kirim = [riwayat_chat[0]] + riwayat_chat[-8:]

        stream = ollama.chat(
            model="llama3",          # Bisa ganti ke "qwen3.5:4b" kalau mau lebih enteng
            messages=konteks_kirim,
            stream=True,             # Teks langsung muncul kata per kata
            keep_alive="30m",        # Tahan model di RAM selama 30 menit
            options={
                "num_predict": 180,  # Batasi panjang jawaban biar nggak ngomel kepanjangan
                "temperature": 0.7
            }
        )

        print("Loji: ", end="", flush=True)
        balasan_penuh = ""

        for chunk in stream:
            potongan = chunk["message"]["content"]
            print(potongan, end="", flush=True)
            balasan_penuh += potongan

        print("\n")

        riwayat_chat.append({
            "role": "assistant",
            "content": balasan_penuh
        })

    except Exception as e:
        riwayat_chat.pop()
        print(f"\nLoji Error: {e}\n")

Jujur gatau sih, yang penting masukin ke blok `try-except` bawel.

A. pas masang si ollama atau si lmao pisan ini pake cmd ya download lagi endingnya. ngabisin storage anjir. note: kalo lu bego atau sistemnya sih?
 
B. cek python dulu nder
<user> python -V (gede anjir, ntar dimuntahin)
ada isinya? kalo gaada ya KOCAK lu ngoding pake apaan

C. cek isi model 
<user>ollama list
-kalo ada isinya bagus. kalo gaada ya donlot kocak

>>>abis ini dites

<user> ollama run llama3
-ga ke run? udah close aja, ga niat lu sama aja
kalo ke run? kamu pasti dicintai crush kamu.

D. eksekusi 

pip install ollama
python isthatyouloji.py

langsung eksekusi ndan.

yang ini babi:

BUKA DI VSCODE YANG INI!
> ollama run llama3 ini yang gw bilang tadi donlot lagi taik
catatan: yaa coba itu di anuin apanya ya anu.. baka ><, cukup oke. ollama pull llma3 <coba dulu ya baby?
kalo bisa ga perlu donlot lagi
