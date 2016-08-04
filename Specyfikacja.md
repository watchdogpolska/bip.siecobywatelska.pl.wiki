# BIP

## Omówienie
Celem projektu jest aplikacji internetowej CMS, która umożliwia zarządzanie Biuletynem Informacji Publicznej, zwany dalej BIP.BIP jest to strona internetowa, którą zobowiązane są utworzyć podmioty zobowiązane do udostępniaia informacji publicznej. W mojej ocenie powinna to być jedyna i podstawowa strona internetowa dla każdego urzędu, czyli ma to wyglądać jak zwykła strona, ale jednocześnie zawierać elementy gwarantujące szczególną wiarygodność publikowanym informacją ze względu na specyfikę działania państwa (odpowiedzialność urzędników, budowanie zaufania, moc prawna pewnych publikacji itd.).

Instytucja publiczna to taka, która wykonuje  zadania publiczne (czyli zadania państwa) lub zarządza majątkiem publicznym (czyli własnością państwa). Może  to być na przykład każde ministerstwo, kuratorium, urząd gminy albo  miasta, urząd wojewódzki, starostwo powiatowe, sąd, Zakład Ubezpieczeń  Społecznych, Narodowy Fundusz Zdrowia, szkoła, biblioteka publiczna,  Polski Czerwony Krzyż, partie polityczne, NSZZ „Solidarność", Naczelna  Izba Aptekarska i wiele innych.

# Założenia
* Strona powinna być zgodna z wymaganiami i regulacjami prawnymi 
    * Ustawa z dnia 6 września 2001 r. o dostępie do informacji publicznej - [Dz.U. 2001 nr 112 poz. 1198](http://www.dziennikustaw.gov.pl/du/2001/s/112/1198/1)
    * Rozporządzenie Ministra Spraw Wewnętrznych i Administracji z dnia 18 stycznia 2007 r. w sprawie Biuletynu Informacji Publicznej - [Dz.U. 2007 nr 10 poz. 68](http://www.dziennikustaw.gov.pl/DU/2007/68/1)
    * Rozporządzenie Rady Ministrów z dnia 12 kwietnia 2012 r. w sprawie  Krajowych Ram Interoperacyjności, minimalnych wymagań dla rejestrów  publicznych i wymiany informacji w postaci elektronicznej oraz  minimalnych wymagań dla systemów teleinformatycznych - [Dz.U. 2012 poz. 526](http://www.dziennikustaw.gov.pl/DU/2012/526/1), w tym powołane wymogi WCAG,
    * Rozporządzenie Rady Ministrów z dnia 12 kwietnia 2012 r. w sprawie Krajowych Ram Interoperacyjności, minimalnych wymagań dla rejestrów publicznych i wymiany informacji w postaci elektronicznej oraz minimalnych wymagań dla systemów teleinformatycznych [Dz.U. 2012 poz. 526](http://www.dziennikustaw.gov.pl/DU/2012/526/1)
* **Tworzenie aplikacji ma mieć szczególny charakter edukacyjny dla wszystkich jego współtwróców**
* Statystki każdej podstrony


# Moduły
## Moduł wiadomości

Biuletyn Informacji Publicznej powinien zapewniać dostęp do aktualnych informacji. Z tego względu winien spełniać zawierać możliwość publikacji wiadomości.

Wiadomości powinny być grupowalne w kategoriach, wyświetlane w obrębie kategorii chronologicznie, a ponadto spełniać wszystkie wymagania dla artykułów. 

Wybrana kategoria lub z góry określona jest kategorią strony głównej. Każda wiadomość ma jedną lub więcej kategorii określonych.


## Moduł artykułów

Artykuły posiadają rewizje, które obejmują co najmniej treść, metadane i załączniki. Każda rewizja ma określony powód zmiany, ale w miarę możliwości domyślnie wypełniony (utworzenie strony, usuwanie).

Możliwe jest ukrycie treści danej rewizji artykułu z powołaniem określonym powodem na wypadek konieczności usunięcia określonych danych z BIP na skutek np. wyroku sądu to nakazującego.

Treść artykułu winna być redagowana w edytorze WYSIWYG.

Operacje utworznenia, edycji winny być możliwe do wykonania przez API JSON.

Każdy artykuł opatrzony jest metadanymi obejmującymi dane w zakresie określonym przez art. 8 UDIP.


## Moduł menu

Menu jest wielopoziomowe. 

Poziom zerowy jest tytułowy i nie stanowi odnośnika

Poziom pierwszy jest wyświetlany zawsze i zawiera odnośnik do artykułu (zawsze do najnowszej rewizji) lub do artykułu

Poziom drugi i następne jest wyświetlany po wejściu do danego elementu menu. Opcjonalna jest możliwość wyświetlania menu zawsze.


## Moduł wyszukujący

Aplikacja winna być wyposażona w moduł wyszukujący umożliwiający odnalezienie informacji opublikowanych na stronie.


## Moduł dziennika

§ 16. 1. Strony BIP są wyposażone w mechanizm dziennika, w którym odnotowywane są zmiany w treści informacji publicznych udostępnianych w BIP oraz próby dokonywania takich zmian przez osoby nieuprawnione.

2. Dzienniki dla tych stron prowadzone są w sposób automatyczny.

3.  Administratorzy stron BIP dokonują kontroli dzienników, o których mowa w  ust. 1, w odniesieniu do podlegających im stron, w każdy dzień  powszedni.

W związku z § 16 ust. 3 rozp. BIP winna być zapewniona możliwość cyklicznego przesyłania aktualnych wpisów do administratorow.


## System autoryzacji

Winny być wyróżnione uprawnienia administracyjne i uprawnienia redakcyjne.

> Osoby,  o których mowa w ust. 1 pkt 2 [redagujące stronę BIP - przzp.], mają dostęp do modułu administracyjnego  strony podmiotowej BIP w oparciu o mechanizmy identyfikacji i  autoryzacji nadzorowane przez administratora strony podmiotowej BIP. " (par. 15 ust. 2 rozp. BIP)


## Moduł rejestru umów

http://bip.gliwice.eu/strona=10702,0,1

Opcjonalnie generyczne rejestry z kolumnami zdefiniowanymi przez użytkownika.


# Narzędzia

Aplikacja zostanie napisana w  PHP przy udziale framework Symfony. Aplikacja będzie wykorzystywać system bazy danych MySQL, lecz o ile jest to możliwe należy podjąć kroki, aby aplikacja była możliwa do uruchomienia równiez na innych systemach bazodanowych. Panel administracyjny będzie wykorzystywa motyw [AdminLTE](https://github.com/almasaeed2010/AdminLTE)

# Zakończenie

##  Dalsze plany