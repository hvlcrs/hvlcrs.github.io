---
title: {{ .Title | jsonify }}
description: {{ .Description | jsonify }}
{{- if not .Date.IsZero }}
date: {{ .Date.Format "2006-01-02" }}
{{- end }}
{{- if not .Lastmod.IsZero }}
lastmod: {{ .Lastmod.Format "2006-01-02" }}
{{- end }}
url: {{ .Permalink | jsonify }}
tags: {{ (.Params.tags | default slice) | jsonify }}
---

# {{ .Title }}

{{ .RenderShortcodes }}
