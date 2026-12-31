#include <iostream>
#include <string>
using namespace std;

int main() {
    int n;

    cout << "Nhap so luot: ";
    if (!(cin >> n) || n < 0 || n > 50) {
        cout << "So luot khong hop le" << endl;
        return 0;
    }

    long long tongGio = 0;
    long long tongDoanhThu = 0;
    int soLuotChamTran = 0;
    int maVePhiCaoNhat = 0;
    long long phiCaoNhat = -1;
    int soDongDocDuoc = 0;
    int soLuotHopLe = 0;

    for (int i = 0; i < n; ++i) {
        int maVe, gioVao, gioRa;

        if (!(cin >> maVe >> gioVao >> gioRa)) {
            cout << "Canh bao: nhap loi hoac thieu du lieu (doc duoc "
                 << soDongDocDuoc << "/" << n << " luot)" << endl;
            break;
        }

        ++soDongDocDuoc;

        if (maVe <= 0 || gioVao < 0 || gioVao > 23 ||
            gioRa < 0 || gioRa > 23 || gioRa < gioVao) {
            cout << "Ve " << maVe << ": du lieu khong hop le" << endl;
            continue;
        }

        int soGio = gioRa - gioVao;
        long long phi;

        if (soGio <= 2) {
            phi = 5000;
        } else {
            phi = 5000 + static_cast<long long>(soGio - 2) * 3000;
        }

        if (phi > 30000) {
            phi = 30000;
        }

        cout << "Ve " << maVe << ": " << soGio
             << " gio, " << phi << " dong" << endl;

        tongGio += soGio;
        tongDoanhThu += phi;
        ++soLuotHopLe;

        if (phi == 30000) {
            ++soLuotChamTran;
        }

        // Chi cap nhat khi phi lon hon de giu ve xuat hien truoc neu bang nhau.
        if (phi > phiCaoNhat) {
            phiCaoNhat = phi;
            maVePhiCaoNhat = maVe;
        }
    }

    if (soDongDocDuoc < n && !cin.eof() && cin.fail()) {
        // Truong hop nhap sai kieu du lieu (khong phai het tep).
        // Canh bao da duoc in o nhanh doc that bai phia tren.
    }

    if (soLuotHopLe == 0) {
        cout << "Khong co du lieu hop le" << endl;
    } else {
        cout << "Tong so gio: " << tongGio << endl;
        cout << "Tong doanh thu: " << tongDoanhThu << " dong" << endl;
        cout << "Ve co phi cao nhat: " << maVePhiCaoNhat
             << " (" << phiCaoNhat << " dong)" << endl;
        cout << "So luot cham tran: " << soLuotChamTran << endl;
    }

    return 0;
}
