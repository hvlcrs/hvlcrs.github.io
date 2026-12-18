{{- $src := .Get "src" -}}
{{- with .Page.Resources.GetMatch $src -}}
[Video]({{ .Permalink }})
{{- else -}}
[Video]({{ $src }})
{{- end -}}
