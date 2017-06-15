# Integration TCPDF dans CI
* Télécharger la librairie [http://sourceforge.net/projects/tcpdf/files/](http://sourceforge.net/projects/tcpdf/files/)
* Décompresser dans application/libraries
* créer fichier Pdf.php
* insérer le code:
```
<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');

require_once dirname(__FILE__) . '/tcpdf/tcpdf.php';

class Pdf extends TCPDF
{

    function __construct()
    {
        call_user_func_array('parent::__construct', func_get_args());
    }

    //Page header
    public function Header() {
        // Logo
        $image_file = base_url("assets/img/logo_pdf.png");
        // $image_file = K_PATH_IMAGES.'logo_example.jpg';
        $this->Image($image_file, 10, 10, 15, '', 'PNG', '', 'T', false, 300, '', false, false, 0, false, false, false);
        // Set font
        $this->SetFont('helvetica', 'B', 20);
        // Title
        $this->Cell(0, 15, 'Exemple création PDF', 0, false, 'C', 0, '', 0, false, 'M', 'M');
    }

    // Page footer
    public function Footer() {
        // Position at 15 mm from bottom
        $this->SetY(-15);
        // Set font
        $this->SetFont('helvetica', 'I', 8);
        // Page number
        $this->Cell(0, 10, 'Page '.$this->getAliasNumPage().'/'.$this->getAliasNbPages(), 0, false, 'C', 0, '', 0, false, 'T', 'M');
    }
```
* dans le contrôleur:
```
        $this->load->library('Pdf');

        $pdf = new Pdf('P', 'mm', 'A4', true, 'UTF-8', false, false);
        $pdf->SetTitle('Mon PDF');
        $pdf->SetHeaderMargin(30);
        $pdf->SetTopMargin(20);
        $pdf->setFooterMargin(20);
        $pdf->SetAutoPageBreak(true);
        $pdf->SetAuthor('Author');
        $pdf->SetDisplayMode('real', 'default');

        $pdf->AddPage();

        $pdf->Write(5, 'Exemple de création de pdf');
        $pdf->Output('My-File-Name.pdf', 'I');
```