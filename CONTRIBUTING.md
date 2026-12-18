# Panduan Kontribusi

Terima kasih sudah ingin berkontribusi! Silakan ikuti panduan berikut.

## 1. Fork & Clone

- Fork repository ini
- Clone fork Anda secara lokal
- Tambahkan upstream: `git remote add upstream https://github.com/E41252686/git-standards-practice.git`

## 2. Buat Branch

```bash
git checkout main
git pull upstream main
git checkout -b fitur/nama-fitur
```

Gunakan prefix branch:

| Prefix | Kegunaan |
|---|---|
| `fitur/` | Fitur baru |
| `perbaikan/` | Bug fix |
| `dokumentasi/` | Perubahan dokumen |

## 3. Standar Commit Message

Gunakan Conventional Commits:

```
<type>(<scope>): <deskripsi singkat>
```

Contoh:

- `feat(auth): add login validation`
- `fix(cart): prevent negative quantity`
- `docs(readme): update installation steps`

Type yang diizinkan: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

## 4. Sebelum Mengirim PR

1. `npm test` — semua test harus hijau
2. `npm run lint` — tidak ada error
3. Commit harus rapi dan terarah

## 5. Membuat Pull Request

- Title mengikuti format commit
- Deskripsi: apa yang berubah dan kenapa
- Tautkan issue jika ada
