# 🚀 Windows Disk & Health Monitor (PowerShell)

Este é um monitor de hardware leve e profissional desenvolvido em PowerShell para acompanhar a saúde de SSDs/HDDs, temperaturas e uso de armazenamento em tempo real.

---

## ✨ Funcionalidades / Features

* **Saúde em Tempo Real (S.M.A.R.T.):** Verifica o status `Healthy` e a vida útil restante.
* **Monitoramento Térmico:** Lê os sensores de temperatura de cada unidade (SSD/HDD).
* **Gestão de Armazenamento:** Exibe espaço livre e total de todas as partições (C:, D:, E:).
* **Interface Limpa:** Organizado em tabelas para fácil leitura técnica.

---

## 🛠️ Como Instalar / How to Install

Para instalar e configurar o monitor no seu computador, abra o **PowerShell como Administrador** e cole o comando abaixo:

```powershell
$path = "C:\MonitorSSD.ps1"; $code = 'while($true){Clear-Host;Write-Host "======================================================" -Fore Cyan;Write-Host "          PAINEL DE MONITORAMENTO PROFISSIONAL" -Fore White;Write-Host "          Data: $(Get-Date -Format "dd/MM/yyyy HH:mm:ss")" -Fore Cyan;Write-Host "======================================================" -Fore Cyan;Get-PhysicalDisk | ForEach-Object {$s=Get-StorageReliabilityCounter -PhysicalDisk $_ -ErrorAction SilentlyContinue;$sd="OK";if($s.RemainingLifePercent -ne $null){$sd="$($s.RemainingLifePercent)%"};$tv=if($s.Temperature -ne $null){$s.Temperature}else{0};$td=if($tv -eq 0){"--"}else{"$($tv)C"};$c="Green";if($tv -gt 55){$c="Yellow"};if($_.HealthStatus -ne "Healthy"){$c="Red"};Write-Host "ID: $($_.DeviceId) | Mod: $($_.FriendlyName.PadRight(15).Substring(0,15)) | Saude: $sd | Temp: $td | Status: $($_.HealthStatus)" -Fore $c};Write-Host "------------------------------------------------------" -Fore Yellow;Write-Host "ESPACO EM DISCO:" -Fore White;Get-Volume | ? DriveLetter -ne $null | % {$l=[math]::Round($_.SizeRemaining/1GB,2);$cv="White";if($l -lt 20){$cv="Yellow"};Write-Host "Drive $($_.DriveLetter): $l GB livres de $([math]::Round($_.Size / 1GB, 2)) GB" -Fore $cv};Write-Host "------------------------------------------------------" -Fore Gray;Start-Sleep -Seconds 60}'; Set-Content -Path $path -Value $code -Force; powershell.exe -ExecutionPolicy Bypass -File $path
