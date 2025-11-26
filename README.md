# Laboratorium 8: Network Policy w Kubernetes

Repozytorium zawiera rozwiązanie zadania z Laboratorium nr 8 (PFSwChO). Celem było wdrożenie aplikacji trójwarstwowej oraz zabezpieczenie warstwy danych (MySQL) za pomocą obiektu `NetworkPolicy`.

## 🏗️ Infrastruktura (Zadanie cz. I)

W klastrze (uruchomionym z CNI Calico) wdrożono następujące komponenty zdefiniowane w `lab8-app.yaml`:

1.  **Frontend:** Deployment `nginx` (3 repliki) + Service `NodePort`.
2.  **Backend:** Deployment `nginx` (1 replika) + Service `ClusterIP`.
3.  **MySQL:** Pod `mysql:5.7` + Service `ClusterIP` (port 3306).

## 🛡️ Polityka Sieciowa (Zadanie cz. II)

Zdefiniowano `NetworkPolicy` w pliku `lab8-policy.yaml`, która realizuje wymagania bezpieczeństwa:
* **Cel:** Zabezpieczenie Poda z etykietą `app: my-sql`.
* **Reguła Ingress:** Ruch przychodzący jest dozwolony **TYLKO** z Podów posiadających etykietę `app: backend`.
* **Port:** Dostęp ograniczony wyłącznie do portu TCP `3306`.

Wszystkie inne połączenia (w tym z Frontendu) są domyślnie odrzucane.

## 🧪 Testy Weryfikacyjne (Dodatkowo Punktowane)

Poprawność polityki zweryfikowano za pomocą narzędzia `nc` (netcat).

### Test A: Próba dostępu z Frontendu
* **Cel:** Potwierdzenie blokady.
* **Polecenie:** `kubectl exec -it $FRONT_POD -- nc -zv -w 2 mysql-service 3306`
* **Wynik:** `Operation timed out`
* **Wniosek:** Polityka poprawnie zablokowała ruch z nieuprawnionego źródła.

### Test B: Próba dostępu z Backendu
* **Cel:** Potwierdzenie dostępu.
* **Polecenie:** `kubectl exec -it $BACK_POD -- nc -zv -w 2 mysql-service 3306`
* **Wynik:** `mysql-service (10.x.x.x:3306) open`
* **Wniosek:** Polityka poprawnie dopuściła ruch z uprawnionego źródła (Backend).

---
*Autor: Artem Zharkov*
