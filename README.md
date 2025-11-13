<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Input Data Per Pasaran</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f7f7f7;
    margin: 30px;
    color: #333;
  }
  h2 { color: #0077cc; }
  label { font-weight: bold; margin-right: 8px; }
  select {
    padding: 8px 12px;
    border-radius: 6px;
    border: 1px solid #ccc;
    font-size: 15px;
    background: #fff;
    margin-bottom: 20px;
  }
  .container {
    display: none;
    margin-top: 10px;
    background: #fff;
    padding: 15px;
    border-radius: 8px;
    box-shadow: 0 0 5px rgba(0,0,0,0.1);
  }
  textarea {
    width: 100%;
    height: 120px;
    padding: 10px;
    font-size: 14px;
    border-radius: 6px;
    border: 1px solid #ccc;
    resize: vertical;
  }
  .btn-group {
    margin-top: 10px;
  }
  button {
    padding: 8px 14px;
    border: none;
    border-radius: 6px;
    font-size: 14px;
    cursor: pointer;
    margin-right: 6px;
    color: #fff;
  }
  .save { background: #28a745; }
  .copy { background: #007bff; }
  .delete { background: #dc3545; }
  button:hover { opacity: 0.85; }
</style>
</head>
<body>

<h2>Data Input Per Pasaran</h2>

<label for="pasaran">Pilih Pasaran:</label>
<select id="pasaran">
  <option value="">-- Pilih Pasaran --</option>
  <option>KYNDERS</option>
  <option>ORLANDO DAY</option>
  <option>HK SIANG</option>
  <option>CAMBODIA</option>
  <option>BULLSEYE</option>
  <option>SIDNEY</option>
  <option>SIDNEY LOTTO</option>
  <option>SINGAPORE</option>
  <option>ORLANDO EVE</option>
  <option>PCSO</option>
  <option>TAIWAN</option>
  <option>HONGKONG</option>
  <option>HONGKONG LOTTO</option>
  <option>TOTO WUHAN</option>
  <option>OREGONLOTTERY</option>
  <option>KINGSTOWN</option>
</select>

<div id="areas"></div>

<script>
const pasarans = [
  "KYNDERS","ORLANDO DAY","HK SIANG","CAMBODIA","BULLSEYE","SIDNEY",
  "SIDNEY LOTTO","SINGAPORE","ORLANDO EVE","PCSO","TAIWAN","HONGKONG",
  "HONGKONG LOTTO","TOTO WUHAN","OREGONLOTTERY","KINGSTOWN"
];

const areasDiv = document.getElementById('areas');

// Buat area teks untuk setiap pasaran
pasarans.forEach(name => {
  const div = document.createElement('div');
  div.className = 'container';
  div.id = 'div-' + name.replace(/\s+/g,'_');

  const textarea = document.createElement('textarea');
  textarea.id = 'ta-' + name.replace(/\s+/g,'_');
  textarea.placeholder = 'Masukkan data untuk ' + name;

  // load dari localStorage jika ada
  const saved = localStorage.getItem('pasaran_' + name);
  if (saved) textarea.value = saved;

  const btnDiv = document.createElement('div');
  btnDiv.className = 'btn-group';

  // tombol simpan
  const saveBtn = document.createElement('button');
  saveBtn.className = 'save';
  saveBtn.textContent = 'Simpan';
  saveBtn.onclick = () => {
    if (confirm('Simpan data untuk ' + name + '?')) {
      localStorage.setItem('pasaran_' + name, textarea.value);
      alert('Data untuk ' + name + ' berhasil disimpan.');
    }
  };

  // tombol salin
  const copyBtn = document.createElement('button');
  copyBtn.className = 'copy';
  copyBtn.textContent = 'Salin';
  copyBtn.onclick = () => {
    navigator.clipboard.writeText(textarea.value);
    alert('Teks untuk ' + name + ' telah disalin ke clipboard.');
  };

  // tombol hapus
  const delBtn = document.createElement('button');
  delBtn.className = 'delete';
  delBtn.textContent = 'Hapus';
  delBtn.onclick = () => {
    if (confirm('Yakin ingin menghapus data untuk ' + name + '?')) {
      textarea.value = '';
      localStorage.removeItem('pasaran_' + name);
      alert('Data untuk ' + name + ' telah dihapus.');
    }
  };

  btnDiv.append(saveBtn, copyBtn, delBtn);
  div.appendChild(textarea);
  div.appendChild(btnDiv);
  areasDiv.appendChild(div);
});

// Ganti tampilan area sesuai pilihan dropdown
document.getElementById('pasaran').addEventListener('change', function() {
  const val = this.value;
  document.querySelectorAll('.container').forEach(div => div.style.display = 'none');
  if (val) {
    const div = document.getElementById('div-' + val.replace(/\s+/g,'_'));
    if (div) div.style.display = 'block';
  }
});
</script>

</body>
</html>
