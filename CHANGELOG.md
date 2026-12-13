[自动同步 AList] v3.67.0

上游发布：https://github.com/AlistGo/alist/releases/tag/v3.67.0

### &nbsp;&nbsp;&nbsp;🚀 Features

- **net**: Optional per-chunk watchdog for multi-part downloads &nbsp;-&nbsp; by @joey-27-q and **Claude Opus 5.5** [<samp>(0148b)</samp>](https://github.com/AlistGo/alist/commit/0148be57)
- **quark**: Support QR code login for Quark Drive &nbsp;-&nbsp; by @skysliences [<samp>(16af4)</samp>](https://github.com/AlistGo/alist/commit/16af47ad)

### &nbsp;&nbsp;&nbsp;🐞 Bug Fixes

- **alist_v3**:
  - Preserve User-Agent header on AList V3 download links &nbsp;-&nbsp; by @mvanhorn [<samp>(120d7)</samp>](https://github.com/AlistGo/alist/commit/120d7898)
- **archive**:
  - Report cache-full download progress in percent &nbsp;-&nbsp; by @farisbasha [<samp>(f7fc8)</samp>](https://github.com/AlistGo/alist/commit/f7fc8711)
- **baidu_youth**:
  - Return user SK refresh error &nbsp;-&nbsp; by @IgorPolyakov [<samp>(af129)</samp>](https://github.com/AlistGo/alist/commit/af1290a2)
- **fs**:
  - Allow filenames with consecutive dots &nbsp;-&nbsp; by @mengskysama [<samp>(9c019)</samp>](https://github.com/AlistGo/alist/commit/9c0192f9)
- **guangyapan**:
  - Fall back to the legacy download URL endpoint &nbsp;-&nbsp; by @okatu-loli [<samp>(7dc74)</samp>](https://github.com/AlistGo/alist/commit/7dc7409c)
- **lanzou**:
  - Support ajaxfiles download endpoint &nbsp;-&nbsp; by @vbzm and **Codex** [<samp>(9be44)</samp>](https://github.com/AlistGo/alist/commit/9be449b1)
- **local**:
  - Hide files with the Windows hidden attribute &nbsp;-&nbsp; by @b84330808 [<samp>(4ef6f)</samp>](https://github.com/AlistGo/alist/commit/4ef6fd9f)
- **quark**:
  - Refresh __puus cookie periodically to keep download signature valid&quot; &nbsp;-&nbsp; by @fffonion [<samp>(38d27)</samp>](https://github.com/AlistGo/alist/commit/38d2739f)
  - Isolate cookies for concurrent downloads &nbsp;-&nbsp; by @fffonion [<samp>(32dc1)</samp>](https://github.com/AlistGo/alist/commit/32dc118e)
- **s3**:
  - Correct listing and multipart upload XML responses &nbsp;-&nbsp; by **alist-dev** [<samp>(566cb)</samp>](https://github.com/AlistGo/alist/commit/566cbf0a)
  - Default mtime to upload time when the client sends none &nbsp;-&nbsp; by @cipherprofessor [<samp>(01090)</samp>](https://github.com/AlistGo/alist/commit/0109025c)
- **security**:
  - Update Go toolchains and networking dependencies &nbsp;-&nbsp; by @okatu-loli [<samp>(eac68)</samp>](https://github.com/AlistGo/alist/commit/eac68d9f)
- **sso**:
  - Activate the device session on SSO and WebAuthn login &nbsp;-&nbsp; by **Abdellatif Anaflous** [<samp>(ab010)</samp>](https://github.com/AlistGo/alist/commit/ab010c35)

##### &nbsp;&nbsp;&nbsp;&nbsp;[View changes on GitHub](https://github.com/AlistGo/alist/compare/v3.66.0...v3.67.0)
