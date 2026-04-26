# noc-monitoring-tool
NOC Smart Monitor L2 is a real-time network tool for CS50. Built with Windows Batch &amp; PowerShell, it automates server pings, parses RTT data, and logs uptime stats. It features a live dashboard, dual-layer error logging, and audio alerts for outages. Designed for L2 technicians, it ensures high-visibility monitoring of critical web infrastructure.


### CODE ###



@echo off
title NOC SMART MONITOR l2 Ali Hassan (PRO LEVEL)
color 0A
setlocal enabledelayedexpansion

:: ================= CONFIG =================
set servers=8.8.8.8 1.1.1.1 google.com cloudflare.com pll.harvard.edu
set interval=3

set /a total_checks=0
set /a total_down=0

set logfile=REPORT_%date:/=-%.txt
set downlog=DOWN_%date:/=-%.txt

echo =============================== > %logfile%
echo NOC SMART REPORT l2 Ali Hassan >> %logfile%
echo Date: %date% %time% >> %logfile%
echo =============================== >> %logfile%

:loop
cls
set /a total_checks+=1
set /a current_down=0

echo ==========================================
echo         NOC SMART DASHBOARD l2 Ali Hassan
echo ==========================================
echo Time: %time%
echo Total Checks: !total_checks!
echo ==========================================
echo.

for %%s in (%servers%) do (

    set "rtt="
    set "status=DOWN"

    for /f "tokens=6 delims== " %%a in ('ping -n 1 %%s ^| find "time="') do (
        set "rtt=%%a"
        set "status=UP"
    )

    if "!status!"=="UP" (
        echo [UP]   %%s - !rtt!
        echo %date% %time% %%s UP !rtt! >> %logfile%
    ) else (
        echo [DOWN] %%s ❌
        echo %date% %time% %%s DOWN >> %logfile%
        echo %date% %time% %%s DOWN >> %downlog%

        set /a total_down+=1
        set /a current_down+=1

        powershell -c "[console]::beep(1000,200)"
    )
)

:: ================= STATS =================
set /a uptime=100 - (total_down * 100 / total_checks)

echo.
echo ==========================================
echo DOWN EVENTS (TOTAL): !total_down!
echo APPROX UPTIME: !uptime!%%
echo ==========================================

echo %date% %time% - CHECK RUN >> %logfile%

timeout /t %interval% >nul
goto loop
