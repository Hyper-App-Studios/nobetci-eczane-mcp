<p align="center"><img src="icon.png" width="96" height="96" alt="Nöbetçi Eczane"></p>

# Nöbetçi Eczane MCP sunucusu

Türkiye'de bugün ve yarın nöbetçi eczaneler: il, ilçe ya da konuma göre. [nobetcieczane.biz](https://nobetcieczane.biz/)'in ücretsiz uzak MCP sunucusu. Hesap ve anahtar istemez.

[English](README.md) · [Kurulum sayfası](https://nobetcieczane.biz/yapay-zeka/) · Resmî MCP Registry: `biz.nobetcieczane/nobetci-eczane`

## Bağlantı

| | |
|---|---|
| Adres | `https://mcp.nobetcieczane.biz/mcp` |
| Bağlantı türü | Streamable HTTP (oturumsuz) |
| Kimlik doğrulama | Yok |
| Sınır | IP başına dakikada 90, günde 1.000 çağrı (UTC günü) |
| Dil | Türkçe (varsayılan) ve İngilizce cevap |
| Veri | Resmi nöbetçi eczane listesinden günde iki kez (09:20 ve 16:30) güncellenir |

Cevapta her eczanenin adresi, telefonu, nöbet saati ve sayfa bağlantısı gelir. Nöbet 09:00'da başlar, ertesi gün 09:00'da biter. Gece 02:00'de geçerli olan liste bir önceki günün listesidir.

## Araçlar

### `nobetci_eczaneler`: bir il ya da ilçenin nöbetçi eczaneleri

| Parametre | Tür | Varsayılan | Açıklama |
|---|---|---|---|
| `il` | metin | | İl adı ya da plaka kodu: `"İstanbul"`, `"istanbul"`, `"34"` |
| `ilce` | metin | | İlçe adı: `"Kadıköy"`, `"kadikoy"`. Tek başına verilirse tüm Türkiye'de aranır |
| `gun` | `"bugun"` \| `"yarin"` | `"bugun"` | Bu akşamki (ya da şu anki) nöbet ya da yarınki |
| `sayfa` | tam sayı 1–50 | 1 | Sayfa başına 20 sonuç |
| `dil` | `"tr"` \| `"en"` | `"tr"` | Cevap dili |

`il`, `ilce` ya da ikisini birden verin. Türkçe harf şart değil.

### `en_yakin_nobetci_eczane`: en yakın nöbetçi eczaneler

| Parametre | Tür | Varsayılan | Açıklama |
|---|---|---|---|
| `lat` | sayı | | Enlem (Türkiye içinde), ör. `40.98` |
| `lng` | sayı | | Boylam (Türkiye içinde), ör. `29.05` |
| `adet` | tam sayı 1–5 | 3 | Kaç eczane |
| `dil` | `"tr"` \| `"en"` | `"tr"` | Cevap dili |

Sonuçlar kuş uçuşu uzaklık ve yürüme ve araç süresiyle gelir.

İki araç da yalnız okur, hiçbir şeyi değiştirmez.

## Kurulum

**Claude** (claude.ai, masaüstü, mobil): Ayarlar → Bağlayıcılar → Özel bağlayıcı ekle. Ad: Nöbetçi Eczane, adres: `https://mcp.nobetcieczane.biz/mcp`, kimlik doğrulama boş.

**ChatGPT**: Ayarlar → Uygulamalar ve bağlayıcılar → Gelişmiş ayarlar → Geliştirici modunu açın, sonra Oluştur. MCP sunucu adresi: `https://mcp.nobetcieczane.biz/mcp`, kimlik doğrulama: yok.

**Claude Code**

```sh
claude mcp add --transport http nobetci-eczane https://mcp.nobetcieczane.biz/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "nobetci-eczane": {
      "url": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "nobetci-eczane": {
      "type": "http",
      "url": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "nobetci-eczane": {
      "httpUrl": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

Menü adları uygulama sürümüne göre biraz farklı olabilir. Adres her yerde aynıdır.

## Örnek sorular

- "Kadıköy'de bu gece hangi eczaneler nöbetçi?"
- "Ankara Çankaya için yarının nöbetçi eczanelerini listele."
- "Bulunduğum yere en yakın nöbetçi eczane hangisi?" (konumunuzu paylaşarak)

## Gizlilik

Hangi aracın çağrıldığını, sorulan il ve ilçeyi, kaç sonuç döndüğünü ve isteği gönderen uygulamanın türünü (ör. Claude, ChatGPT) kaydederiz. IP adresinizi ve paylaştığınız konumu kaydetmeyiz; sınır için IP yalnız o an sayılır. Altyapı sağlayıcımız Cloudflare kendi güvenlik kayıtlarını tutar.

## Cevapları kullanma

Asistanınızın verdiği cevabı kişisel olarak kullanabilirsiniz. Veriyi bir sitede ya da uygulamada gösterecekseniz kaynak olarak [nobetcieczane.biz](https://nobetcieczane.biz/)'e bağlantı verin. Toplu kopyalama ve yeniden yayın yasaktır ([kullanım koşulları](https://nobetcieczane.biz/kullanim-kosullari/)).

Nöbetçi Eczane bağımsızdır; Türk Eczacıları Birliği'ne, eczacı odalarına ya da bir kamu kurumuna bağlı değildir. Aradığınız ilaç belliyse gitmeden önce eczaneyi arayın.

## Bu depo

Bu depoda doküman, resmî MCP Registry kaydı ([`server.json`](server.json)) ve ikon var. Sunucu kodu ve veri burada yok. MIT lisansı yalnız bu dokümanı kapsar, sunucunun döndürdüğü eczane verisini kapsamaz.

Daha yüksek sınır mı gerekiyor ya da bir sorun mu buldunuz? support@nobetcieczane.biz adresine yazın ya da bir issue açın.

Hyper App Studios tarafından yapıldı.
