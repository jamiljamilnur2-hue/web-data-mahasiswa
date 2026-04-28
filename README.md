# web-data-mahasiswa
<!DOCTYPE html>
<html lang="id">

<head>
    <title>Form Data Mahasiswa</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #000000;
            padding: 20px;
            max-width: 800px;
            margin: auto;
        }

        .kotak {
            background: #0c41bc;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 30px;
        }

        h3 {
            margin-top: 0;
            color: #ffffff;
            text-align: center;
        }

        input,
        select,
        textarea {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 14px;
        }

        .btn-group {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }

        button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        .btn-simpan {
            background: #27ae60;
            color: white;
        }

        .btn-reset {
            background: #eb4d4b;
            color: white;
        }

        button:hover {
            opacity: 0.9;
        }

        .tabel-hasil {
            background: #ffffff;
            padding: 20px;
            border-radius: 12px;
        }

        .tabel-hasil h4 {
            margin-top: 0;
            color: #333;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }

        th,
        td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #f2f2f2;
            color: #333;
            font-weight: bold;
        }

        tr:nth-child(even) {
            background-color: #fafafa;
        }
    </style>
</head>

<body>

    <div class="kotak">
        <h3>Form Data Mahasiswa</h3>
        <form id="formMahasiswa">
            <input type="text" id="nama" placeholder="Nama Lengkap" required>
            <input type="text" id="nim" inputmode="numeric" pattern="[0-9]*" placeholder="NIM" required>

            <select id="jk" required>
                <option value="">Jenis Kelamin</option>
                <option value="Laki-laki">Laki-laki</option>
                <option value="Perempuan">Perempuan</option>
            </select>

            <select id="prodi" required>
                <option value="">Pilih Program Studi</option>
                <option value="Teknik Informatika">Teknik Informatika</option>
                <option value="Teknik Elektro">Teknik Elektro</option>
                <option value="Sistem Informasi">Sistem Informasi</option>
                <option value="Sistem Informasi">Bisnis Digital</option>
            </select>

            <textarea id="alamat" placeholder="Alamat Lengkap" rows="3"></textarea>

            <div class="btn-group">
                <button type="submit" class="btn-simpan">Daftar</button>
                <button type="reset" class="btn-reset">Batal</button>
            </div>
        </form>
    </div>

    <div class="tabel-hasil">
        <h4>Data Mahasiswa Terdaftar</h4>
        <table>
            <thead>
                <tr>
                    <th>NIM</th>
                    <th>Nama</th>
                    <th>L/P</th>
                    <th>Prodi</th>
                    <th>Alamat</th>
                </tr>
            </thead>
            <tbody id="isiTabel">
            </tbody>
        </table>
    </div>

    <script>
        // Ambil elemen form dan tabel
        const form = document.getElementById('formMahasiswa');
        const tabel = document.getElementById('isiTabel');

        // Fungsi saat tombol Daftar diklik
        form.addEventListener('submit', function (event) {
            // Mencegah refresh halaman
            event.preventDefault();

            // Ambil data dari form
            const nama = document.getElementById('nama').value;
            const nim = document.getElementById('nim').value;
            const jk = document.getElementById('jk').value;
            const prodi = document.getElementById('prodi').value;
            const alamat = document.getElementById('alamat').value;

            // Buat baris baru (tr)
            const row = tabel.insertRow();

            // Masukkan data ke kolom (td)
            row.innerHTML = `
                <td>${nim}</td>
                <td>${nama}</td>
                <td>${jk}</td>
                <td>${prodi}</td>
                <td>${alamat}</td>
            `;

            // Reset form setelah data masuk
            form.reset();
        });
    </script>

</body>

</html>
